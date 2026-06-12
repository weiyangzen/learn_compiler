# Research: sources/linux/arch/alpha/kernel/process.c

## Purpose
This file contains Alpha-specific process and reboot mechanics. It handles CPU idle hooks, reboot/halt/poweroff sequencing, thread startup state, fork-time register copying, ELF core register extraction, and limited stack unwinding for wait-channel reporting.

## Important APIs/Data Structures
`struct halt_info` carries reboot mode and restart command through cross-CPU shutdown. The major exported interfaces are `machine_restart()`, `machine_halt()`, `machine_power_off()`, `start_thread()`, `dump_elf_thread()`, and `dump_elf_task()`. Internal helpers include `common_shutdown_1()`, `common_shutdown()`, `copy_thread()`, `thread_saved_pc()`, and `__get_wchan()`.

The code works directly with Alpha `struct pt_regs`, `struct switch_stack`, and `thread_info` PCB/FPU/TLS fields rather than using generic register abstractions.

## Control Flow
Shutdown paths converge in `common_shutdown()`, which sends `common_shutdown_1()` to all CPUs via `on_each_cpu()`. The per-CPU handler disables interrupts, updates HWRPB processor flags, optionally stops secondary CPUs, lets the active machine vector run `kill_arch`, stops SRM paging, and finally halts the processor. `machine_restart()`, `machine_halt()`, and `machine_power_off()` differ only in the reboot command passed into this sequence.

Process creation flows through `copy_thread()`. It clones the parent's saved register frame and switch stack, initializes child return conventions, sets up a kernel thread entry path when `args->fn` is present, and seeds Alpha-specific state such as HAE cache, userspace stack pointer, TLS `pcb.unique`, and FPU flags. `start_thread()` later resets registers for `execve()`.

## Dependencies
The file depends on scheduler/task core headers, Alpha HWRPB and PAL helpers, FPU control routines, SMP shutdown support, and machine-vector callbacks from `alpha_mv`.

## Integration Points
It integrates with generic reboot infrastructure through `pm_power_off` and machine restart hooks, with fork/exec through `copy_thread()` and `start_thread()`, and with crash/core-dump code through the ELF dump helpers. It also depends on board-specific teardown via `alpha_mv.kill_arch`.

## Risks
This code manipulates raw saved-register layouts and firmware-visible flags, so regressions are architectural and hard to debug. `copy_thread()` is especially sensitive because mistakes break fork, kernel threads, TLS, or FPU startup. Shutdown sequencing also assumes SRM/MILO and SMP interactions remain valid for all Alpha machine vectors.

## Test/Build Signals
Build signals include the exported symbols and linkage against Alpha low-level entry code. Runtime signals come from successful fork/exec, kernel thread startup, clean reboot/halt/poweroff, valid core dumps, and meaningful stack traces from `__get_wchan()`/`show_regs()`.
