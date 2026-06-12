# Research: sources/linux/arch/mips/ralink/bootrom.c

## Purpose
This file exposes the Ralink boot ROM contents through debugfs. It is a diagnostics helper intended for developers inspecting the SoC’s built-in boot ROM region.

## Important APIs/data structures
- Fixed mapping constants `BOOTROM_OFFSET` and `BOOTROM_SIZE`.
- Static `membase` pointer using `KSEG1ADDR`.
- `bootrom_show()`: seq-file callback that dumps the ROM bytes.
- `DEFINE_SHOW_ATTRIBUTE(bootrom)` and `bootrom_setup()`: debugfs plumbing.

## Control flow
At `postcore_initcall` time, `bootrom_setup()` creates a read-only debugfs file named `bootrom`. When that file is read, `bootrom_show()` writes the entire boot ROM region directly into the seq file using `seq_write()`.

## Dependencies
- Linux debugfs and seq-file support.
- Fixed uncached KSEG1 mapping to the boot ROM physical address.

## Integration points
- Enabled only when `CONFIG_DEBUG_FS` selects this object from the Ralink Makefile.
- Provides a simple debugging hook for firmware or silicon analysis workflows.

## Risks
- The dump exposes raw ROM contents to users with debugfs access.
- The file assumes the ROM is directly readable through the fixed KSEG1 address on all supported Ralink SoCs that build it.

## Test/build signals
- The presence of `/sys/kernel/debug/bootrom` at runtime indicates successful registration.
- Reading the file should return exactly `BOOTROM_SIZE` bytes if the mapping is valid.
