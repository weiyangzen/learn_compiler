# Research: sources/linux/drivers/firmware/efi/Makefile

## Purpose
This Makefile maps EFI configuration symbols to the driver objects and subdirectories that implement the EFI subsystem. It is the build integration point for core EFI support, capsule updates, runtime wrappers, CPER decoding, architecture runtime setup, sysfb, early console, and optional platform tables.

## Important APIs/Data Structures
The significant build variables are `obj-*`, `subdir-*`, and per-architecture object lists. `obj-$(CONFIG_EFI)` builds `efi.o`, variables, reboot, memory attributes, TPM, and memory map support. `arm-obj-*` and `riscv-obj-*` select architecture initialization/runtime files. Other symbols select `capsule-loader.o`, `cper*.o`, `efi-pstore.o`, `apple-properties.o`, `embedded-firmware.o`, and `sysfb_efi.o`.

## Control Flow
Kbuild evaluates config symbols, adds object files to the built-in or module lists, and descends into `libstub` when `CONFIG_EFI_STUB` is enabled. Some core support is conditionally tied to nonempty capsule-loader settings so common capsule code is present when loader support exists.

## Dependencies
The file depends on Kconfig symbols from `drivers/firmware/efi/Kconfig`, architecture symbols, and external EFI files not in this work item such as `vars.o`, `reboot.o`, `memattr.o`, `memmap.o`, and architecture runtime files.

## Integration Points
This Makefile connects feature Kconfig choices to the source files in this research group. It also reaches into subdirectories such as `test/`, `stmm/`, and `libstub`, and exposes sysfb integration via `CONFIG_SYSFB`.

## Risks
Incorrect object gating can create unresolved symbols, missing sysfs devices, or code built for architectures that do not provide required hooks. Sanitizer exceptions for runtime wrappers matter because EFI runtime virtual mappings may not have normal KASAN shadow coverage.

## Test/Build Signals
Signals are successful `drivers/firmware/efi/` builds under representative x86, ARM, ARM64, RISC-V, and COMPILE_TEST configurations. Object presence can be verified from `.config` and build logs. Runtime coverage depends on booting with EFI and enabling feature-specific configs.
