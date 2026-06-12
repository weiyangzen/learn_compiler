# Research: sources/linux/tools/power/acpi/tools/ec/ec_access.c

## Purpose

`ec_access.c` is a command-line utility for reading, dumping, and writing the first ACPI embedded controller debugfs I/O window.

## Important APIs and Data Structures

Key constants are `EC_SPACE_SIZE` and `SYSFS_PATH`. Global option state records read/write mode, sleep delay, byte offsets, and write value. Public internal routines include `usage()`, `parse_opts()`, `dump_ec()`, `read_ec_val()`, `write_ec_val()`, and `main()`.

## Control Flow

Options select one of dump, single-byte read, or single-byte write. `main()` opens `/sys/kernel/debug/ec/ec0/io` read-only or write-only, then either reads 256 bytes, optionally sleeps and prints changed bytes, seeks and reads one byte, or seeks and writes one byte.

## Dependencies

It depends on POSIX file operations, `getopt()`, debugfs EC support, and sufficient permissions to access the EC debug file.

## Integration Points

The tool gives userspace direct access to the kernel EC debugfs export for diagnostics and manual testing.

## Risks

Writing EC bytes can affect platform firmware behavior. Option validation has tight bounds but cannot validate semantic safety. The path is hard-coded to `ec0` and does not support multiple EC devices.

## Test and Build Signals

Signals include `ec -h`, successful dumps under debugfs-enabled kernels, single-byte reads matching dump output, write failures without privileges, and changed-byte marking after `-s` sleeps.
