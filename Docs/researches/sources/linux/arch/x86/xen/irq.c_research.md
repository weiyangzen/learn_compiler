# Research: sources/linux/arch/x86/xen/irq.c

## Purpose
Installs Xen-specific interrupt-flag and halt behavior into x86 paravirtual IRQ operations, and exposes a helper to force event-channel callback delivery.

## Important APIs/Data Structures
- `xen_force_evtchn_callback()`: issues a trivial hypercall so Xen rechecks pending event channels after the callback mask is cleared.
- `xen_safe_halt()` and `xen_halt()`: Xen-aware halt/block operations.
- `xen_init_irq_ops()`: writes Xen implementations into `pv_ops.irq` and `x86_init.irqs.intr_init`.

## Control Flow
During Xen guest initialization, mode-specific boot code calls `xen_init_irq_ops()`. That replaces save/disable/enable semantics for the early interrupt-disabled environment, assigns Xen-specific halt functions, and points interrupt controller initialization at `xen_init_IRQ`. At runtime, `xen_halt()` chooses between a vCPU-down hypercall and a scheduler block depending on current interrupt state.

## Dependencies
- Xen scheduler, version, and vCPU hypercalls.
- Generic x86 paravirt IRQ hooks and Xen event-channel initialization code.

## Integration Points
- Used by PV boot directly and by shared Xen setup logic.
- Event-channel delivery and interrupt idle behavior across the guest depend on these hooks being installed.

## Risks
- Early `pv_ops.irq.irq_enable = BUG_func` is intentional because that path should not be used before later setup; misuse will crash loudly.
- `xen_safe_halt()` treats `SCHEDOP_block` failure as fatal.

## Test/Build Signals
- Small but central integration file: basic idle/block behavior and event-channel callback delivery test it.
- The explicit `noinstr` annotations mark paths expected to run in sensitive entry/idle contexts.
