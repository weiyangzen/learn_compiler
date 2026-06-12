# Research: sources/linux/arch/m68k/include/asm/bootinfo.h

## Purpose
This header wraps the m68k boot information record interface with configuration-dependent helper declarations used during early boot.

## Important APIs/Data Structures
It includes the UAPI definition of `struct bi_record` and conditionally exposes `save_bootinfo(const struct bi_record *bi)` and `process_uboot_commandline(char *commandp, int size)`. When `CONFIG_BOOTINFO_PROC` or `CONFIG_UBOOT` are disabled, those names become inline no-ops.

## Control Flow
Control flow is mostly compile-time selection. Early boot code can call `save_bootinfo()` and `process_uboot_commandline()` unconditionally, and Kconfig decides whether they perform real work or reduce to empty inline stubs.

## Dependencies
The file depends on `<uapi/asm/bootinfo.h>` for the record layout and on Kconfig options `CONFIG_BOOTINFO_PROC` and `CONFIG_UBOOT`.

## Integration Points
It integrates early machine boot parsing, proc-exposed bootinfo retention, and U-Boot command line processing without forcing callers to scatter `#ifdef`s.

## Risks
The stub pattern is convenient, but it can hide missing functionality in configurations where callers implicitly expect side effects. Because it participates in early boot, any mismatch in `struct bi_record` interpretation is also high impact.

## Test/Build Signals
Signals are successful build across both enabled and disabled Kconfig combinations and correct bootinfo preservation or U-Boot command line handling at runtime.
