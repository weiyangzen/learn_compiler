# Research: sources/linux/include/linux/hardirq.h

## Purpose
This header defines generic hard IRQ and NMI context entry/exit helpers, plus IRQ synchronization declarations.

## Important APIs/Data Structures
Public functions include `synchronize_irq()`, `synchronize_hardirq()`, `irq_enter()`, `irq_enter_rcu()`, `irq_exit()`, and `irq_exit_rcu()`. Macros `__irq_enter`, `__irq_enter_raw`, `__irq_exit`, `__irq_exit_raw`, `__nmi_enter`, `nmi_enter`, `__nmi_exit`, and `nmi_exit` manipulate preempt count, lockdep, accounting, context tracking, ftrace, and architecture hooks.

## Control Flow
Interrupt handlers enter hardirq context through IRQ entry helpers, run handling code, and exit through IRQ exit helpers, optionally processing softirqs. NMI entry immediately marks NMI context before tracing, disables lockdep, calls architecture hooks, and restores state on exit.

## Dependencies
The header depends on context tracking, preemption, lockdep, ftrace IRQ hooks, scheduler accounting, virtual time accounting, and architecture hardirq definitions.

## Integration Points
Architecture interrupt entry code and low-level IRQ handling paths use these helpers to coordinate RCU, scheduler accounting, lockdep, tracing, and softirq processing.

## Risks
Entry/exit calls must be balanced or preempt count and lockdep state become corrupted. NMI nesting is limited by `NMI_BITS`; overflow triggers `BUG_ON()`. Raw variants skip time accounting and are only appropriate for fast paths.

## Test/Build Signals
Build signals include architecture hardirq support and `CONFIG_NO_HZ_FULL` branches. Runtime signals include correct IRQ/NMI nesting state, RCU watching transitions, lockdep hardirq annotations, and no stuck preempt count after interrupt handling.
