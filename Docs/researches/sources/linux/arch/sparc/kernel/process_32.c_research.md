# Research: sources/linux/arch/sparc/kernel/process_32.c

## Purpose
This file implements the SPARC32-specific parts of task lifecycle management: idle behavior, machine restart/poweroff hooks, register and stack dumping, FPU cleanup, thread copy during fork/clone, and blocked-task wait-channel lookup.

## Important APIs/Data Structures
- Global hooks and state: `sparc_idle`, `pm_power_off`, `scons_pwroff`, `last_task_used_math`, `current_set`.
- Lifecycle helpers: `arch_cpu_idle()`, `machine_halt()`, `machine_restart()`, `machine_power_off()`, `exit_thread()`, `flush_thread()`, `copy_thread()`, `__get_wchan()`.
- Diagnostics: `show_regs()` and `show_stack()`.
- `struct pt_regs`, `struct thread_info`, `struct reg_window32`, and `struct sparc_stackf` are the core SPARC32 execution-state structures.

## Control Flow
`arch_cpu_idle()` delegates to a platform-provided idle callback when present. Restart/halt/poweroff paths synchronize interrupt state, use PROM calls, and in poweroff optionally toggle the AUXIO power register when serial-console policy allows it. `show_regs()` and `show_stack()` walk the current windowed register frame and stack frames for diagnostics. `exit_thread()` and `flush_thread()` snapshot FPU state if the task currently owns it, then clear ownership markers. `copy_thread()` is the main fork path: it snapshots parent FPU state when needed, allocates the child trap frame near the top of the kernel stack, initializes kernel-thread or user-thread startup state, clones or synthesizes a user stack frame if a new stack was requested, applies SunOS-style or `clone3()` return semantics, and installs TLS into `%g7` when `CLONE_SETTLS` is set. `__get_wchan()` walks saved kernel frames until it finds a non-scheduler PC.

## Dependencies
- PROM and platform firmware: `prom_halt()`, `prom_reboot()`, `prom_feval()`, `of_console_device`.
- AUXIO and SBUS helpers for power control.
- Scheduler/process internals: `task_stack_page()`, `task_thread_info()`, `current_pt_regs()`, `ret_from_fork`, `ret_from_kernel_thread`.
- FPU save helpers such as `fpsave()`, PSR manipulation helpers, and thread flags like `TIF_USEDFPU`.

## Integration Points
`process.c` feeds clone arguments into this file’s `copy_thread()` implementation. Signal delivery and ptrace both rely on the same register-window and FPU state layout maintained here. Reboot and poweroff overlap conceptually with `reboot.c`, but this file carries the SPARC32-specific implementations tied to AUXIO and PROM behavior.

## Risks
Thread duplication is tightly coupled to SPARC register-window semantics and kernel stack layout. Errors in stack-frame cloning, PSR/PIL setup, or SunOS child-return conventions would break process startup in ways that are hard to diagnose. FPU ownership handling also differs between SMP and UP builds, so regressions can be configuration-specific.

## Test/Build Signals
There are no dedicated tests in the file. Build signals include `CONFIG_SMP` and `CONFIG_COMPAT`-sensitive FPU ownership logic and references to low-level fork return stubs. Runtime signals are boot/reboot correctness, sensible oops backtraces from `show_regs()`/`show_stack()`, and successful process creation under `fork`, `clone`, and kernel-thread creation.
