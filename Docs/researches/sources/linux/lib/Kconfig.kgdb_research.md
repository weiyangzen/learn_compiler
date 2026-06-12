# Research: sources/linux/lib/Kconfig.kgdb

## Purpose
This file defines KGDB and KDB configuration. KGDB enables remote kernel debugging through gdb, while KDB provides an in-kernel command frontend when selected.

## Important APIs and data structures
The primary symbols are `HAVE_ARCH_KGDB`, `HAVE_ARCH_KGDB_QXFER_PKT`, and menuconfig `KGDB`. Subfeatures include `KGDB_HONOUR_BLOCKLIST`, `KGDB_SERIAL_CONSOLE`, `KGDB_TESTS`, `KGDB_TESTS_ON_BOOT`, `KGDB_TESTS_BOOT_STRING`, `KGDB_LOW_LEVEL_TRAP`, `KGDB_KDB`, `KDB_DEFAULT_ENABLE`, `KDB_KEYBOARD`, `KDB_CONTINUE_CATASTROPHIC`, and `ARCH_HAS_EARLY_DEBUG`.

## Control flow
KGDB is available only when the architecture supports it and `DEBUG_KERNEL` is enabled. Once enabled, Kconfig offers serial-console transport, test-suite boot controls, low-level trap handling for specific architectures, KDB frontend support, default KDB command permissions, keyboard input, and panic/oops continuation behavior.

## Dependencies
KGDB depends on architecture support and debug kernel configuration. Serial-console support selects `CONSOLE_POLL` and `MAGIC_SYSRQ` and depends on TTY/VT. Blocklist support depends on kprobes and modules. Keyboard KDB input depends on VT, KGDB_KDB, non-PARISC, and I/O port support.

## Integration points
This file is sourced by `Kconfig.debug` under generic debugging instruments. It controls build and behavior of kernel debugger components outside this subset and interacts with sysrq, console polling, kprobes, breakpoint handlers, and architecture-specific debug entry points.

## Risks
Debugger support can change trap handling and system behavior during crashes. KDB command permissions can expose arbitrary memory read/write or register modification if enabled. Continuing after catastrophic errors is explicitly unsafe. Early-debug support is architecture-sensitive and may not be available during all boot phases.

## Test/build signals
Build signals include successful KGDB/KDB object compilation for supported architectures and transports. Runtime signals include breaking into KGDB via sysrq-g on a serial console, running configured KGDB tests, and verifying KDB command enablement matches `KDB_DEFAULT_ENABLE`.
