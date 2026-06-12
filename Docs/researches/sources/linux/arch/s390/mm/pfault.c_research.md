# Research: sources/linux/arch/s390/mm/pfault.c

## Purpose
Implements s390 z/VM pseudo-page-fault support, allowing a guest to block only the faulting task instead of the whole virtual CPU when host-paged-out memory is touched.

## Important APIs/Data Structures
- Early parameter `nopfault` disables the feature.
- DIAG request blocks `pfault_init_refbk` and `pfault_fini_refbk` configure and tear down pfault handling via DIAG 0x258.
- Interrupt entry `pfault_interrupt()` handles both initial and completion signals.
- Global state: `pfault_lock`, `pfault_list`, and per-task `thread.pfault_wait`.
- Init/teardown hooks: `__pfault_init()`, `__pfault_fini()`, `pfault_irq_init()`, `pfault_cpu_dead()`.

## Control Flow
Early init registers an external interrupt handler, then enables the feature with `pfault_init()`. On an initial pfault interrupt, the current task is marked `TASK_UNINTERRUPTIBLE`, added to `pfault_list`, and flagged for reschedule so it blocks on return to userspace. On a completion interrupt, the task is located by PID token and either awakened immediately if already sleeping or marked `pfault_wait = -1` so a later initial interrupt becomes a no-op. CPU hot-unplug drains any waiting tasks to avoid stranded sleepers.

## Dependencies
- z/VM DIAG 0x258 support and external interrupt registration.
- Per-task thread state fields and scheduler interfaces.
- CPU hotplug framework for cleanup on CPU death.

## Integration Points
- Hooks into external interrupt handling (`EXT_IRQ_CP_SERVICE`).
- Couples host paging behavior to guest task scheduling.
- Exported init/fini helpers are used by higher-level pfault setup code in the architecture.

## Risks
- Completion interrupts can race ahead of initial interrupts; the `pfault_wait` state machine must remain exact.
- The code assumes userspace-origin faults before it blocks the current task; kernel-context misuse would be dangerous.
- Feature availability is hypervisor-dependent, and partial initialization falls back by disabling pfault globally.

## Test/Build Signals
- `early_initcall(pfault_irq_init)` is the main activation point.
- Boot parameter `nopfault` provides an easy runtime A/B switch.
- Operational validation comes from successful DIAG enablement and correct task sleep/wakeup behavior under z/VM memory pressure.
