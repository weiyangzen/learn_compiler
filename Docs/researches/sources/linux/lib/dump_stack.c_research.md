# Research: sources/linux/lib/dump_stack.c

## Purpose
This file provides the generic `dump_stack()` implementation for architectures that do not override it, plus shared helpers for printing task and system context around stack/register dumps.

## Important APIs/Data Structures
Exported APIs are `dump_stack_lvl()` and `dump_stack()`. Other public helpers in this file are `dump_stack_set_arch_desc()`, `dump_stack_print_info()`, and `show_regs_print_info()`. The file stores an optional architecture description string in `dump_stack_arch_desc_str` and conditionally prints the vmlinux build ID.

## Control Flow
`dump_stack_set_arch_desc()` formats an architecture-specific description during init. `dump_stack_print_info()` prints CPU, UID, PID, command name, kdump state, taint state, kernel release/version, preemption model, optional build ID, optional hardware description, and worker/stop/SCX context. `dump_stack_lvl()` serializes printk output unless the current CPU is in panic, calls the internal stack dump path, and releases serialization. `dump_stack()` calls `dump_stack_lvl(KERN_DEFAULT)`.

## Dependencies
The file depends on kernel printing, build IDs, scheduler state, credentials, SMP CPU IDs, kexec state, UTS namespace data, stop-machine diagnostics, panic detection, and architecture `show_stack()`.

## Integration Points
Generic kernel diagnostics, warnings, and modules can call `dump_stack()` or `dump_stack_lvl()`. Architectures can call `dump_stack_print_info()` or `show_regs_print_info()` from their own dump implementations.

## Risks
Stack dumping can occur in panic or fragile contexts, so printk CPU synchronization is conditional to avoid deadlock. The printed task data is diagnostic and may race with concurrent state changes. Architecture overrides must preserve equivalent context printing if they bypass this generic implementation.

## Test/Build Signals
Signals include successful builds on architectures using generic dump stack, manual or selftest-triggered stack dumps, log output containing CPU/task/version context, taint/build-ID variations, and panic-path checks that avoid printk synchronization deadlock.
