# Research: sources/linux/kernel/debug/debug_core.c

## Purpose
This file is the generic KGDB/KDB debug core. It manages debugger entry from exceptions, CPU roundup and quiescence, software breakpoints, debugger I/O module registration, sysrq/panic/reboot integration, console forwarding to GDB, and switching between KDB and GDB frontends.

## Important APIs and Data Structures
- `kgdb_info[NR_CPUS]` stores per-CPU debugger registers, task, state flags, IRQ depth, and entry counts.
- `kgdb_break[]` stores software breakpoint slots and saved instructions.
- Global state includes `kgdb_connected`, `dbg_io_ops`, `kgdb_active`, `dbg_kdb_mode`, `kgdb_single_step`, and `kgdb_cpu_doing_single_step`.
- Breakpoint APIs include `dbg_set_sw_break()`, `dbg_remove_sw_break()`, `dbg_activate_sw_breakpoints()`, `dbg_deactivate_sw_breakpoints()`, and `dbg_remove_all_break()`.
- Entry APIs include `kgdb_handle_exception()`, `kgdb_nmicallback()`, `kgdb_nmicallin()`, `kgdb_breakpoint()`, and `kgdb_panic()`.
- I/O registration APIs include `kgdb_register_io_module()` and `kgdb_unregister_io_module()`.

## Control Flow
An exception enters `kgdb_handle_exception()`, initializes `struct kgdb_state`, checks recursive entry, and calls `kgdb_cpu_enter()` as a potential master. The master disables hardware breakpoints, records per-CPU state, acquires the master lock, optionally rounds up other CPUs into slave loops, deactivates software breakpoints, disables tracing, and then runs either `kdb_stub()` or `gdb_serial_stub()`. Return codes can pass events between KDB and GDB or request switching the master CPU. Exit reactivates breakpoints, releases slave CPUs, restores tracing/watchdogs/IRQs/RCU, and releases `kgdb_active`.

Software breakpoints are validated by temporarily installing and removing an architecture breakpoint, stored in `kgdb_break[]`, activated by patching breakpoint instructions, and deactivated by restoring saved instructions. I/O module registration initializes the backend, registers architecture/debug callbacks, module and reboot notifiers, sysrq `g`, and optional kgdb console.

## Dependencies
The core depends on architecture KGDB operations, breakpoint instruction definitions, nofault kernel memory copy, SMP/NMI/IPI mechanisms, raw spinlocks, RCU, tracing, watchdogs, console and sysrq subsystems, reboot and module notifiers, lockdown security checks, and the GDB/KDB frontends declared in `debug_core.h`.

## Integration Points
Architecture exception handlers call `kgdb_handle_exception()` and provide `arch_kgdb_ops`. KGDB I/O drivers register through `kgdb_register_io_module()`. KDB uses this core for CPU quiescence and breakpoint handling. GDB uses `gdbstub.c` through `gdb_serial_stub()`. Panic, sysrq, reboot, module loading, and console output all hook into this file.

## Risks
This code runs in exception/NMI-like contexts and intentionally stops other CPUs, so deadlocks are the dominant risk. Recursive debugger entry can remove all breakpoints or panic. Incorrect breakpoint restoration can corrupt kernel text. Lockdown can force a KDB fallback or abort GDB memory writes. CPU roundup timeouts leave other CPUs running while the debugger assumes quiescence, weakening debugging consistency.

## Test and Build Signals
Build coverage depends on `CONFIG_KGDB`, `CONFIG_KGDB_KDB`, `CONFIG_SMP`, and `CONFIG_MAGIC_SYSRQ`. Runtime signals include booting with `kgdbwait`, entering via sysrq `g`, connecting GDB over a registered I/O backend, setting/removing breakpoints, switching KDB/GDB, testing panic entry without `panic_timeout`, and checking no lockdep or watchdog failures during entry/exit.
