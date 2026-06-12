# Research: sources/linux/drivers/net/wireless/ath/ath10k/coredump.c

## Purpose

`coredump.c` implements ath10k firmware crash dump support for `CONFIG_DEV_COREDUMP`. It defines per-hardware memory layouts, computes RAM dump sizes, selects layouts by target version/hardware revision/bus, allocates crash storage, builds the binary `ATH10K-FW-DUMP` file with TLV sections, and submits the dump to Linux devcoredump after firmware recovery.

## Important APIs and Data Structures

- Large static `ath10k_mem_section` arrays describe safe register subranges for supported chips, including QCA6174 variants and IPQ/QCA4019 ranges.
- Static `ath10k_mem_region` arrays define dumpable memory regions by type, target address, length, optional name, and optional section table. Region types include register, DRAM, AXI, IRAM, IOSRAM, IOREG, and MSA.
- `hw_mem_layouts[]` maps hardware ID, `enum ath10k_hw_rev`, and bus to a region table. Supported entries include QCA6174 PCI/SDIO, QCA9377, QCA988x, QCA9984, QCA9888, QCA99x0, QCA4019 AHB, and WCN3990 SNOC.
- Public APIs are `ath10k_coredump_get_mem_layout()`, `_ath10k_coredump_get_mem_layout()`, `ath10k_coredump_new()`, `ath10k_coredump_submit()`, `ath10k_coredump_create()`, `ath10k_coredump_register()`, `ath10k_coredump_unregister()`, and `ath10k_coredump_destroy()`.
- `ath10k_coredump_mask` controls inclusion of register dumps, Copy Engine data, and RAM data.
- Crash content is sourced from `ar->coredump.fw_crash_data`, including GUID, timestamp, register dump array, CE crash data, and optional `ramdump_buf`.

## Control Flow

During device creation, `ath10k_coredump_create()` allocates `struct ath10k_fw_crash_data` unless coredumps are disabled through `ath10k_coredump_mask == 0`. During core registration, `ath10k_coredump_register()` checks whether RAM dumping is enabled, computes total RAM dump size with `ath10k_coredump_get_ramdump_size()`, and allocates the RAM dump buffer if the current hardware has a known memory layout.

When crash capture begins, code outside this file calls `ath10k_coredump_new()` while holding `dump_mutex`. That function returns the reusable crash storage after generating a fresh GUID and real-time timestamp, or returns `NULL` when coredumps are disabled.

`ath10k_coredump_submit()` builds and publishes the dump. It calls `ath10k_coredump_build()`, which first calculates the final buffer length from the fixed file header plus enabled TLV sections. It allocates a vmalloc buffer, locks `dump_mutex`, fills metadata from `struct ath10k` and the crash-data snapshot, appends TLVs for register data, Copy Engine data, and optional RAM data, unlocks, and returns the buffer. `ath10k_coredump_submit()` then passes ownership to `dev_coredumpv()`.

Unregistration and destruction free the RAM dump buffer and crash-data storage. `ath10k_coredump_destroy()` also clears pointers and lengths to avoid stale references.

## Dependencies

The file depends on `core.h`/`coredump.h` for shared ath10k state and ABI structures, `debug.h` for warnings, and `hw.h` for hardware IDs and constants. Kernel dependencies include `linux/devcoredump.h`, `linux/utsname.h`, GUID/time helpers, endian conversion, vmalloc, and export support. Runtime crash data is filled by other driver components that snapshot registers, Copy Engine state, and RAM before submission.

## Integration Points

- `core.c` creates/registers/unregisters/destroys coredump storage and calls `ath10k_coredump_submit()` from firmware restart handling.
- Firmware or bus crash handlers use `ath10k_coredump_new()` to obtain the current crash-data object under `dump_mutex`.
- `ath10k_core_copy_target_iram()` uses `_ath10k_coredump_get_mem_layout()` even when RAM coredumps are disabled so IRAM recovery can still find the register/IRAM region layout.
- Userspace consumes the devcoredump binary ABI defined by `ATH10K-FW-DUMP`, `ATH10K_FW_CRASH_DUMP_VERSION`, and the TLV structures in `coredump.h`.

## Risks

- Memory layout tables are hardware-specific and address-sensitive. A wrong start/length/section can cause failed diagnostic reads, incomplete dumps, or reads from unsafe target ranges.
- `ath10k_coredump_get_mem_layout()` intentionally returns `NULL` when RAM dump masking is disabled, while `_ath10k_coredump_get_mem_layout()` bypasses that mask. Callers must choose the correct helper.
- RAM dump allocation can be large because it sums every configured region and per-region headers; memory pressure can disable RAM dump capture for a device.
- `ath10k_coredump_build()` computes `len` before locking `dump_mutex` and copies under the lock. Any future mutation of lengths outside the lock would risk buffer size mismatches.
- `ath10k_coredump_unregister()` assumes `fw_crash_data` exists. The devcoredump-disabled inline path in the header avoids calls when `CONFIG_DEV_COREDUMP` is off, but runtime mask handling still requires careful call ordering.
- The dump file is a userspace ABI; changes to struct layout, magic, version, TLV IDs, or memory region type values must be treated as compatibility changes.

## Test and Build Signals

- Build with `CONFIG_DEV_COREDUMP=y` to compile this implementation, and without it to verify `coredump.h` inline stubs satisfy callers.
- Runtime signals include successful coredump registration for hardware with a known `hw_mem_layouts[]` entry, nonzero RAM dump buffer length when RAM dumps are enabled, and a devcoredump object after a simulated firmware crash.
- Tests should vary `ath10k_coredump_mask` across disabled, registers-only, CE-only, RAM-only, and combined masks.
- Hardware-layout regression checks should verify each supported target version/hardware revision/bus tuple resolves to the intended region table.
- Dump parsers should validate magic, version, total length, GUID/timestamp presence, firmware/hardware metadata, TLV lengths, CE count, and RAM region headers.
