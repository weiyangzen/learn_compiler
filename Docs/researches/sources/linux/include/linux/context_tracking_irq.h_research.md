# Research: sources/linux/include/linux/context_tracking_irq.h

## Purpose
Declares IRQ and NMI context-tracking hooks used when idle context tracking is enabled.

## Important APIs/Data Structures
The public hooks are `ct_irq_enter()`, `ct_irq_exit()`, `ct_irq_enter_irqson()`, `ct_irq_exit_irqson()`, `ct_nmi_enter()`, and `ct_nmi_exit()`. With `CONFIG_CONTEXT_TRACKING_IDLE` disabled, they become inline no-ops.

## Control Flow
IRQ and NMI entry code calls the enter hook on arrival and the exit hook when returning, allowing context tracking to account for interrupt nesting and RCU watching transitions. The `_irqson` variants support call sites that enter with interrupts enabled.

## Dependencies
The header is gated entirely by `CONFIG_CONTEXT_TRACKING_IDLE`. Real state definitions live in `context_tracking_state.h`, which also includes this header for declarations.

## Integration Points
Architecture interrupt entry/exit code and generic IRQ/NMI handling use these hooks to coordinate with RCU dynticks and idle tracking.

## Risks
Unbalanced or misplaced calls corrupt nesting state and can lead to RCU idle accounting bugs. Stubs must remain inline and cheap so generic code can call them unconditionally.

## Test/Build Signals
Build with `CONFIG_CONTEXT_TRACKING_IDLE=y` and disabled. Runtime validation should include interrupt and NMI activity while CPUs enter/leave idle, with no RCU watching warnings or nesting underflows.
