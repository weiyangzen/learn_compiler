# Research: sources/linux/kernel/irq/pm.c

## Purpose
`pm.c` implements interrupt power-management behavior for system suspend and resume. It tracks action suspend flags, disables non-wakeup interrupts during suspend, arms wakeup interrupts, handles wakeup events, and resumes early or normal interrupt lines.

## Important APIs/Data Structures
- Action accounting APIs: `irq_pm_install_action()` and `irq_pm_remove_action()` update `nr_actions`, `force_resume_depth`, `no_suspend_depth`, and `cond_suspend_depth`.
- Suspend/resume APIs: `suspend_device_irqs()`, `resume_device_irqs()`, internal `suspend_device_irq()`, `resume_irq()`, and `resume_irqs()`.
- Wake APIs: `irq_pm_handle_wakeup()` and `rearm_wake_irq()`.
- State bits include `IRQS_SUSPENDED`, `IRQS_PENDING`, `IRQD_WAKEUP_ARMED`, and `IRQD_IRQ_ENABLED_ON_SUSPEND`.
- A syscore resume hook, `irq_pm_syscore_resume()`, resumes `IRQF_EARLY_RESUME` interrupts before the normal device resume phase.

## Control Flow
When handlers are installed or removed, this file updates per-descriptor counters that summarize whether all actions are no-suspend, conditionally suspendable, or force-resume. Suspend scans all IRQ descriptors, skips nested-thread descriptors, leaves unused/chained/no-suspend IRQs alone, arms wakeup IRQs when configured, optionally enables disabled wake IRQs on chips that require it, otherwise marks the descriptor suspended and disables or masks it. Any descriptor requiring synchronization is followed by `synchronize_irq()`. Resume clears wake-armed state, restores disabled wake IRQs that were enabled for suspend, enables suspended IRQs, and can force-resume descriptors whose actions requested it.

## Dependencies
The file depends on descriptor iteration, IRQ descriptor locks, IRQ settings helpers, chip flags such as `IRQCHIP_ENABLE_WAKEUP_ON_SUSPEND` and `IRQCHIP_MASK_ON_SUSPEND`, PM core wake notification through `pm_system_irq_wakeup()`, and syscore registration.

## Integration Points
`manage.c` calls install/remove hooks as actions are requested and freed. The system suspend core calls `suspend_device_irqs()` and `resume_device_irqs()`. IRQ flow handlers call `irq_pm_handle_wakeup()` when an armed wakeup interrupt fires during suspend. Drivers influence behavior through request flags such as `IRQF_NO_SUSPEND`, `IRQF_COND_SUSPEND`, `IRQF_FORCE_RESUME`, and `IRQF_EARLY_RESUME`, plus `irq_set_irq_wake()`.

## Risks
The depth counters require all shared actions to use compatible PM flags; warnings flag inconsistent combinations. Wakeup IRQs may be temporarily enabled during suspend and must be restored exactly on resume. Nested threaded interrupts are skipped, so parent interrupt behavior must handle their suspend state. Incorrect chip flags can either mask wake sources or leave non-wakeup interrupts active during suspend.

## Test/Build Signals
Build coverage depends on suspend and syscore support. Runtime signals include successful suspend/resume without device interrupts during suspended phases, wakeup events reported to PM core, early-resume IRQs available during syscore resume, balanced wake depth from `irq_set_irq_wake()`, and no warnings from inconsistent action suspend flags.
