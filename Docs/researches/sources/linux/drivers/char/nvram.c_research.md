# Research: sources/linux/drivers/char/nvram.c

## Purpose
Exposes platform NVRAM as `/dev/nvram`, manages checksum-aware reads and writes on supported architectures, and optionally publishes decoded PC CMOS state through `/proc/driver/nvram`.

## Important APIs/Data Structures
- `arch_nvram_ops`: exported architecture-specific backend for x86, including byte access, bulk read/write, size, checksum update, and initialization.
- `nvram_misc_read()` / `nvram_misc_write()`: userspace file operations using bounded temporary buffers.
- `nvram_misc_ioctl()`: handles architecture-specific maintenance ioctls such as `NVRAM_INIT` and `NVRAM_SETCKS`.
- `nvram_misc_open()` / `nvram_misc_release()`: enforce exclusive-open and single-writer rules through `nvram_open_cnt` and `nvram_open_mode`.
- PC helpers: `__nvram_check_checksum()`, `__nvram_set_checksum()`, `pc_nvram_read()`, `pc_nvram_write()`.

## Control Flow
- On x86, all direct RTC-indexed CMOS access is serialized with `rtc_lock` because index/data port pairs are globally shared.
- `nvram_module_init()` queries `nvram_get_size()`, registers the misc device, and on x86 creates `/proc/driver/nvram`.
- Reads and writes clamp to device size and page size, copy through temporary buffers, and forward to `nvram_read()` / `nvram_write()`.
- PC backends reject bulk access with `-EIO` when the stored checksum is invalid; administrative ioctls can reinitialize contents or recompute checksum.

## Dependencies
- Depends on generic NVRAM helpers (`nvram_read`, `nvram_write`, `nvram_get_size`) and platform definitions from `linux/nvram.h` and architecture headers.
- On x86 uses the MC146818 RTC port access model and the global `rtc_lock`.
- Optional procfs reporting depends on `CONFIG_PROC_FS`.

## Integration Points
- Publishes `arch_nvram_ops` for internal kernel consumers.
- User ABI consists of `/dev/nvram` seekable byte access plus ioctl maintenance commands.
- On PPC, the ioctl path integrates with PowerMac partition helpers and `ppc_md.nvram_sync`.

## Risks
- NVRAM contents are checksum-protected but still mutable; incorrect writes can corrupt firmware settings.
- Open-state tracking is global and intentionally restrictive, so misuse can block writers or exclusive opens system-wide.
- Procfs decoding is x86-specific and encodes legacy assumptions about floppy, disk, and graphics CMOS fields.

## Test/Build Signals
- Registered by `module_init(nvram_module_init)`.
- Build and runtime behavior vary substantially across `CONFIG_X86`, `CONFIG_PPC`, `CONFIG_PPC32`, `CONFIG_M68K`, and `CONFIG_PROC_FS`.
- The procfs path and exported `arch_nvram_ops` are useful integration signals, but there are no dedicated in-file tests.
