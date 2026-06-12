# Research: sources/linux/include/linux/kdebug.h

## Purpose
`kdebug.h` exposes die-notifier infrastructure for architecture trap, fault, and oops notification paths.

## Important APIs and Data Structures
`struct die_args` packages registers, message string, error code, trap number, and signal number. APIs include `register_die_notifier()`, `unregister_die_notifier()`, and `notify_die()`.

## Control Flow
Architecture exception code calls `notify_die()` with an `enum die_val`, message, register state, error, trap, and signal. Registered notifier blocks can inspect or react to the event.

## Dependencies
The header depends on `asm/kdebug.h` for `enum die_val` and architecture-specific definitions, and forward-declares `struct notifier_block`.

## Integration Points
Kprobes, KGDB/KDB, tracing, crash diagnostics, and architecture fault handlers can participate in die notification.

## Risks
Notifiers run in fragile exception contexts and must avoid unsafe sleeping or recursion. Architecture differences in `die_val` and `pt_regs` shape consumer behavior.

## Test/Build Signals
Build signals include architecture-specific kdebug support. Runtime signals include notifier registration, trap/oops paths invoking `notify_die()`, and debugger/probe interaction under faults.
