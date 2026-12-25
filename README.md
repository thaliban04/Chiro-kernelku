# KagamiChihiro GKI Kernel — Infinix Note 30 (`X6833B` / MT6789)

Kernel **GKI 2.0 (`android12-5.10-lts`, Linux `5.10.276`)** resmi berbasis AOSP yang dioptimalkan dan terverifikasi **100% GKI KMI (`7.298 / 7.298` simbol cocok, `0` mismatch, `0` missing)** untuk **Infinix Note 30 (`X6833B`, MediaTek Helio G99 / `MT6789`)** dan perangkat Android `android12-5.10` GKI 2.0 lainnya.

---

## Ringkasan 3 Branch

| Branch | Basis Kernel | KernelSU-Next | SUSFS | NoMount | Fitur Tambahan | Manager APK yang Selaras |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`chihiro-upstream`** *(Rekomendasi)* | AOSP `android12-5.10-lts` (`5.10.276`) | `dev` (`33768`) | `v2.4.0` (`10182e2`) | Built-in (`=y`) | Backport **`epoll_pwait2`**, ZRAM (`LZ4`/`ZSTD`), TCP **BBR** (default), **CAKE** + `fq_codel` | `KernelSU_Next_v3.4.2-413-g32cfed95*_33768-release.apk` |
| **`chihiro-nomount`** | AOSP `android12-5.10-lts` (`5.10.276`) | `dev` (`33768`) | `v2.4.0` (`10182e2`) | Built-in (`=y`) | Backport **`epoll_pwait2`**, ZRAM (`LZ4`/`ZSTD`), jaringan GKI standar | `KernelSU_Next_v3.4.2-413-g32cfed95*_33768-release.apk` |
| **`chihiro-rebase`** | AOSP `android12-5.10-lts` (`5.10.276`) | `v3.4.2` (`33355`) | `v2.4.0` (`10182e2`) | Tidak (GKI murni) | Backport **`epoll_pwait2`**, stabil murni AOSP `android12-5.10-lts` | `KernelSU_Next_v3.4.2*_33355-release.apk` |

---

## Fitur Lengkap Kernel

### 1. Basis Resmi AOSP `android12-5.10-lts` (`5.10.276`) & Verifikasi GKI KMI 100%
- Dibangun langsung di atas tree resmi Google AOSP **`android12-5.10-lts`** (`Linux 5.10.276`) dengan proteksi ABI/KMI (`CONFIG_MODVERSIONS=y`, `CONFIG_ASM_MODVERSIONS=y`) tetap utuh.
- Terverifikasi otomatis terhadap `android/abi_gki_aarch64.xml`: **7.298 / 7.298 simbol KMI cocok 100,00%** (`0` mismatch, `0` missing), termasuk simbol krusial modul vendor MediaTek (`devm_kmalloc`, `i2c_transfer`, `dput`, `iput`, `__alloc_skb`, `__cfi_slowpath`, `__stack_chk_guard`, `platform_driver_unregister`, `__clk_get_hw`).
- Seluruh driver perangkat keras di `/vendor/lib/modules` & `/vendor_boot` (`mali_kbase.ko`, Wi-Fi/BT, kamera, audio, touchscreen, modem) dapat dimuat normal tanpa konflik.

### 2. Toolchain & Keamanan Kompilasi Modern
- Dikompilasi dengan **AOSP Clang 19.0.0 (`r530567`)** + **LLD 19.0.0** menggunakan **Clang ThinLTO (`CONFIG_LTO_CLANG_THIN=y`)**.
- **Proteksi CFI Aman untuk Modul Vendor Clang 12**: `CONFIG_CFI_CLANG=y` dan `CONFIG_CFI_CLANG_SHADOW=y` tetap aktif (menjaga ekspor `__cfi_slowpath` `0x2cd90edd`), disertai pengaman pada `handle_cfi_failure()` (`kernel/cfi.c`) agar ketidakcocokan hash CFI lintas-versi Clang hanya mencatat peringatan (`WARN_RATELIMIT`) tanpa menyebabkan kernel panic.
- **Kompatibilitas Stack Protector GKI**: `CONFIG_STACKPROTECTOR_PER_TASK` dinonaktifkan secara terkendali agar simbol `__stack_chk_guard` (`0x8f678b07`) tetap diekspor untuk modul `.ko` bawaan pabrik.
- Tetap mempertahankan fitur keamanan GKI standar: `CONFIG_ARM64_SW_TTBR0_PAN=y`, `CONFIG_KASAN_HW_TAGS=y`, `CONFIG_KFENCE=y`, dan `CONFIG_HZ_250=y`.

### 3. Root Tingkat Kernel: KernelSU-Next
- Menggunakan **KernelSU-Next** terintegrasi langsung (built-in) dengan kprobe hook native:
  - Branch `chihiro-upstream` & `chihiro-nomount`: **KernelSU-Next `dev` (`33768`, commit `32cfed95`)**.
  - Branch `chihiro-rebase`: **KernelSU-Next `v3.4.2` (`33355`, stable release)**.
- Mendukung manajemen root per-aplikasi (App Profile), SELinux Hide, Kernel Umount, dan kompatibel penuh dengan modul Zygisk/Meta-module modern.

### 4. Stealth & Anti-Deteksi: SUSFS `v2.4.0` (Terbaru)
Seluruh fitur inti **SUSFS `v2.4.0`** (`simonpunk/susfs4ksu`, branch `gki-android12-5.10`) terintegrasi penuh melalui supercall bridge `ksu_handle_sys_reboot` (`SUSFS_MAGIC`):
- **`SUS_PATH`**: Menyembunyikan path sensitif dan sub-path dari syscall aplikasi non-root.
- **`SUS_MOUNT`**: Menyembunyikan mount mencurigakan di `/proc/self/{mounts,mountinfo,mountstat}` dan menetapkan `mnt_id`/`mnt_group_id` palsu.
- **`SUS_KSTAT`**: Spoofing metadata (`stat`/`statx`) file/direktori tertentu.
- **`SPOOF_UNAME`**: Spoofing string `uname` di tingkat kernel.
- **`HIDE_KSU_SUSFS_SYMBOLS`**: Menyembunyikan simbol KSU & SUSFS pada tahap kompilasi (`scripts/kallsyms.c`, pembaruan SUSFS `10182e2`) tanpa overhead runtime dan tanpa salah menyembunyikan simbol kernel sah.
- **`SPOOF_CMDLINE_OR_BOOTCONFIG`**: Spoofing `/proc/bootconfig` / `/proc/cmdline` (mis. status bootloader verified boot).
- **`OPEN_REDIRECT`**: Pengalihan pembukaan file target ke file lain secara transparan.
- **`SUS_MAP`**: Menyembunyikan file ter-mmap dari `/proc/<pid>/{maps,smaps,smaps_rollup,map_files,mem,pagemap}`.
- **`PRIORITY_UID_FILTER`**: Menyaring UID tertentu dari syscall `getpriority`/`setpriority`/`ioprio_get`/`ioprio_set`.
- **Logging Senyap**: `CONFIG_KSU_SUSFS_ENABLE_LOG` dinonaktifkan agar tidak meninggalkan jejak log SUSFS di `dmesg`.

### 5. NoMount Built-in (`chihiro-upstream` & `chihiro-nomount`)
- Terintegrasi langsung sebagai bagian dari kernel (`CONFIG_NOMOUNT=y` di `fs/nomount/`) tanpa perlu memuat LKM terpisah, membantu penyembunyian mount modul secara native di level VFS.

### 6. Backport Android 16 (`epoll_pwait2`) & Optimasi Memori/Jaringan
- **Backport Syscall `epoll_pwait2` (`#441`, Linux 5.11+)**: Aktif di semua 3 branch (`__arm64_sys_epoll_pwait2` & `__arm64_compat_sys_epoll_pwait2`) untuk menghilangkan error `BLASTBufferQueue errno=38 (ENOSYS)` di Android 16 secara total, tanpa mengubah 1 pun CRC KMI.
- **Memori**: `CONFIG_ZSMALLOC=y`, `CONFIG_ZRAM=y`, `CONFIG_CRYPTO_LZ4=y`, & `CONFIG_CRYPTO_ZSTD=y` built-in untuk efisiensi manajemen RAM multitasking (`chihiro-upstream` & `chihiro-nomount`).
- **Jaringan**:
  - **TCP BBR (`CONFIG_TCP_CONG_BBR=y`)** aktif sebagai algoritma congestion control default (`CONFIG_DEFAULT_TCP_CONG="bbr"`) untuk latensi lebih stabil dan throughput lebih baik pada jaringan seluler/Wi-Fi.
  - **CAKE (`CONFIG_NET_SCH_CAKE=y`)** & **`fq_codel`** (`CONFIG_DEFAULT_NET_SCH="fq_codel"`) tersedia built-in untuk mengurangi bufferbloat.

### 7. Pengemasan AnyKernel3 Aman untuk GKI 2.0
- Menggunakan kernel mentah (`Image`) dengan skrip `anykernel.sh` yang memeriksa versi kernel `5.10` dan menggunakan alur `split_boot` (mendukung partisi `boot` GKI baik dengan maupun tanpa ramdisk).

---

## Panduan Flashing

> [!IMPORTANT]
> **Selalu backup partisi `boot` (`boot_a` / `boot_b`) terlebih dahulu** sebelum flashing agar mudah dikembalikan jika diperlukan.

1. Unduh file `.zip` kernel sesuai branch yang diinginkan dan **APK KernelSU-Next Manager yang selaras versinya** dari halaman [Releases](https://github.com/thaliban04/Chiro-kernelku/releases):
   - Untuk **`chihiro-upstream`** & **`chihiro-nomount`** → gunakan Manager **`33768`** (`spoofed` disarankan untuk stealth maksimal, atau versi standar).
   - Untuk **`chihiro-rebase`** → gunakan Manager **`33355`** (`v3.4.2`, `spoofed` atau standar).
2. Flash `.zip` kernel melalui **Custom Recovery** (TWRP/OrangeFox) atau **Horizon Kernel Flasher / Franco Kernel Manager**.
3. Reboot ke sistem, lalu install APK KernelSU-Next Manager yang sesuai.

---

## Build Ulang via GitHub Actions (Manual)

Repository ini dilengkapi workflow [`.github/workflows/build-clang19.yml`](.github/workflows/build-clang19.yml) yang **hanya berjalan saat dipicu secara manual** (`workflow_dispatch`):
1. Buka tab **Actions** → pilih **Build KagamiChihiro GKI Kernel (Clang 19)**.
2. Klik **Run workflow**, pilih branch (`chihiro-upstream`, `chihiro-nomount`, atau `chihiro-rebase`), lalu klik **Run workflow**.
3. Workflow akan mengunduh AOSP Clang 19 (`r530567`), mengompilasi `Image`, menjalankan verifikasi GKI KMI terhadap `android/abi_gki_aarch64.xml`, dan mengunggah artefak `.zip` AnyKernel3 siap flash.

---

## Kredit
- [Google AOSP (`android12-5.10-lts`)](https://android.googlesource.com/kernel/common)
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- [SUSFS4KSU (`simonpunk`)](https://gitlab.com/simonpunk/susfs4ksu)
- [NoMount (`maxsteeel`)](https://github.com/maxsteeel/nomount)
- [AnyKernel3 (`osm0sis`)](https://github.com/osm0sis/AnyKernel3)

