# Research: sources/linux/arch/s390/kernel/nmi.c

## Purpose
Implements s390 machine-check/NMI handling, including save-area allocation, severe-damage stop logic, register-validity checks, deferred machine-check work scheduling, and guest-specific machine-check backup paths.

## Important APIs/Data Structures
- `struct mcck_struct`: per-CPU deferred machine-check work flags (`kill_task`, `channel_report`, `warning`, `stp_queue`, `mcck_code`).
- Save-area management: `nmi_alloc_mcesa_early()`, `nmi_alloc_mcesa()`, `nmi_free_mcesa()`.
- Severe-damage path: `nmi_print_info()` and `s390_handle_damage()`.
- Main handlers: `s390_handle_mcck()` and `s390_do_machine_check(struct pt_regs *regs)`.
- Validation/backup helpers: `nmi_registers_valid()` and `s390_backup_mcck_info()`.

## Control Flow
- Early boot allocates a static machine-check extended save area if vector or guarded-storage state must be preserved before the allocator is available; later CPUs use dynamic allocations.
- `s390_do_machine_check()` runs in NMI context, updates timing/IRQ stats, decodes the machine-check interruption code, and classifies damage types.
- Fatal processing or storage damage sends the system to `s390_handle_damage()`, which emergency-stops CPUs, resets the machine, prints state via SCLP, and enters disabled wait.
- Recoverable conditions are accumulated into the per-CPU `mcck_struct`; after NMI exit the deferred `s390_handle_mcck()` path drains channel reports, warning handling, STP work, and SIGKILL delivery for unrecoverable user tasks.
- When a machine check occurs while running a guest, the handler backs up guest-specific state and may set the SIE return code so KVM reinjects damage into the guest instead of the host.

## Dependencies
- Depends on lowcore machine-check save areas, control-register helpers, crash-stop logic, SCLP emergency printing, CRW handling, STP, KVM guest state, vector/FPU/guarded-storage semantics, and NMI entry helpers.

## Integration Points
- `entry.S` routes machine-check frames to `s390_do_machine_check()`.
- KVM consumes guest backup info written by `s390_backup_mcck_info()`.
- Deferred warning, channel-report, and STP work integrate with generic scheduler/signal and s390 platform subsystems.

## Risks
- This path runs under extreme fault conditions; assumptions about valid register state are explicitly revalidated and still may fail.
- The distinction between host damage and guest damage is subtle and crucial for KVM correctness.
- Some fatality heuristics, such as repeated instruction-processing damage tracking, are time-window based and intentionally conservative.
- Because severe-damage handling rewrites PSWs and control bits during collapse, small ordering mistakes can make dumps less analyzable.

## Test/Build Signals
- `early_initcall(machine_check_init)` enables key machine-check submasks, so boot-time initialization is observable.
- Real validation requires hardware or virtual environments capable of generating channel reports, warnings, STP damage, and guest machine checks.
- There are no local tests; regressions are usually discovered only in fault-injection or real-fault scenarios.
