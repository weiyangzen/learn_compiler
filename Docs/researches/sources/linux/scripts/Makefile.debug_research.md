# Research: sources/linux/scripts/Makefile.debug

## Purpose
`Makefile.debug` assembles debug-info flags for C, assembler, Rust, and linker commands.

## Important APIs/data structures
It manages `DEBUG_CFLAGS`, `DEBUG_RUSTFLAGS`, `debug-flags-y`, and updates `KBUILD_CFLAGS`, `KBUILD_AFLAGS`, `KBUILD_RUSTFLAGS`, and `KBUILD_LDFLAGS`.

## Control flow
The fragment starts with `-g`, conditionally adds split DWARF, DWARF version, reduced debug info, Rust debuginfo level, and zlib/zstd debug-section compression flags.

## Dependencies
It depends on compiler, assembler, linker, and Rust support for selected debug options, plus configuration symbols such as `CONFIG_DEBUG_INFO_DWARF5`.

## Integration points
Included by the main build setup so all object compile rules inherit consistent debug flags.

## Risks
Some assembler/linker combinations need explicit `-Wa` handling. Compression and DWARF-version flags must match toolchain capabilities.

## Test/build signals
Compile, assemble, and link commands should show the expected debug flags; resulting objects/vmlinux should contain the configured debug format.
