# Research: sources/linux/kernel/debug/Makefile

## Purpose
This Makefile selects the kernel debugger objects built from `kernel/debug/` based on KGDB and KDB configuration.

## Important APIs and Data Structures
- `obj-$(CONFIG_KGDB) += debug_core.o gdbstub.o` builds the generic KGDB core and GDB remote protocol stub.
- `obj-$(CONFIG_KGDB_KDB) += kdb/` descends into the KDB frontend directory when KDB support is enabled.

## Control Flow
Kbuild evaluates the `CONFIG_KGDB` and `CONFIG_KGDB_KDB` symbols. Enabling KGDB compiles the core debugger and GDB stub. Enabling KGDB_KDB additionally includes the `kdb/` subdirectory, whose own Makefile selects KDB command/frontend objects.

## Dependencies
The file depends on Kbuild's `obj-*` expansion and the configuration symbols produced by kernel debug Kconfig entries.

## Integration Points
This is the top-level build integration for the files researched in `debug_core.c`, `gdbstub.c`, `debug_core.h`, and the KDB subdirectory. It controls whether debugger code is present in the kernel image.

## Risks
Misconfiguring this file could build KDB without the core KGDB objects or omit the GDB stub required by KGDB. Because it is small, the main risk is dependency drift if source files are renamed or split.

## Test and Build Signals
The build signal is straightforward: kernels with `CONFIG_KGDB=y/m` should compile `debug_core.o` and `gdbstub.o`; kernels with `CONFIG_KGDB_KDB=y` should also recurse into `kernel/debug/kdb/`. `make V=1` or generated `built-in.a` contents can confirm inclusion.
