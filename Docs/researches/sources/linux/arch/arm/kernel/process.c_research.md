# Research: sources/linux/arch/arm/kernel/process.c

## Purpose
This file implements ARM task/process mechanics outside the scheduler core: idle hooks, register dumping, thread state reset/copy, wait-channel extraction, and MMU-era auxiliary mappings such as the vectors page, sigpage, and vDSO placement.

## Important APIs/data structures
- Idle hooks: `arch_cpu_idle()`, `arch_cpu_idle_prepare()`, `arch_cpu_idle_enter()`, `arch_cpu_idle_exit()`.
- Register dump helpers: `__show_regs_alloc_free()`, `__show_regs()`, `show_regs()`.
- Thread lifecycle: `exit_thread()`, `flush_thread()`, `copy_thread()`.
- Stack unwinding helper: `__get_wchan()`.
- Aux mapping support: `get_gate_vma()`, `in_gate_area()`, `arch_setup_additional_pages()`.
- Globals: `arm_pm_idle`, per-CPU `__entry_task`, `thread_notify_head`, `signal_page`, `gate_vma`.

## Control flow
Idle entry uses the platform override `arm_pm_idle` when present, otherwise `cpu_do_idle()`. Entry/exit helpers also manage FIQ enablement and LED trace hooks.

Thread state paths reset hardware breakpoints, TLS, floating-point state, and notifier-managed thread extensions. `copy_thread()` clones current register state for userspace forks or synthesizes a kernel-thread frame when `args->fn` is set, then points the saved CPU context at `ret_from_fork`.

`__get_wchan()` walks a saved stack frame chain until it finds a non-scheduler PC. Under MMU builds, gate-vma helpers expose the vectors page to ptrace and `/proc/<pid>/mem`, while `arch_setup_additional_pages()` allocates the sigpage and vDSO area, records the sigpage virtual address in `mm->context`, and tolerates non-fatal vDSO installation failure.

## Dependencies
- Scheduler and task-stack helpers from `<linux/sched*.h>`.
- ARM register/unwind/TLS support from `<asm/processor.h>`, `<asm/stacktrace.h>`, `<asm/tls.h>`.
- VDSO and signal-page integration via `<asm/vdso.h>` and local `"signal.h"`.
- Thread extensibility via `<asm/thread_notify.h>`.

## Integration points
- Called from generic idle, fork, exec, and exit paths.
- Cooperates with ptrace/hw-breakpoint logic, signal delivery, vDSO installation, and ARM vectors-page conventions.
- Exports notifier infrastructure for thread state extensions such as ThumbEE.

## Risks
- Register-copying and synthetic fork context setup are security-sensitive and ABI-sensitive.
- `arch_setup_additional_pages()` mixes sigpage, vDSO, and random placement logic; mapping mistakes can break signal return or userspace helper entry.
- Wait-channel recovery depends on unwind correctness.

## Test/build signals
- Config gates include `CONFIG_SMP`, `CONFIG_STACKPROTECTOR`, `CONFIG_MMU`, `CONFIG_KUSER_HELPERS`, and VDSO-related options.
- Validation signals include successful fork/kernel-thread creation, correct `show_regs()` output during faults, working signal return, and visible `[vectors]`/`[sigpage]` behavior in user processes.
