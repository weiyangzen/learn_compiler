# Research: sources/linux/kernel/irq/spurious.c

## Purpose
`spurious.c` detects, reports, mitigates, and optionally polls for spurious or misrouted interrupts. It tracks unhandled interrupt ratios, disables lines that appear stuck, supports boot/module options for misrouted IRQ recovery, and exposes shared logic for threaded IRQ accounting.

## Important APIs/Data Structures
- `note_interrupt()` is called after interrupt handling to account for `irqreturn_t` results and detect spurious behavior.
- Misroute recovery uses `try_one_irq()`, `misrouted_irq()`, `poll_spurious_irqs()`, `irqfixup`, `irq_poll_cpu`, and `irq_poll_active`.
- Reporting uses `bad_action_ret()`, `__report_bad_irq()`, and `report_bad_irq()`.
- Module/boot parameters include `noirqdebug`, `irqfixup`, and `irqpoll`.
- Per-descriptor state includes `irq_count`, `irqs_unhandled`, `last_unhandled`, `threads_handled`, `threads_handled_last`, `IRQS_POLL_INPROGRESS`, and `IRQS_SPURIOUS_DISABLED`.

## Control Flow
After a handler result is available, `note_interrupt()` ignores polling or explicitly polled IRQs, reports bogus return values, and handles threaded IRQs by deferring spurious detection until the next hard interrupt when only a thread was woken. Unhandled results increment a short-window unhandled counter; optional misroute recovery scans other shared IRQ descriptors and invokes their handlers under poll-in-progress state. Every 100,000 interrupts, if more than 99,900 were unhandled, the file reports the IRQ, marks it spurious-disabled, increments disable depth, disables the line, and starts a timer to periodically poll disabled spurious IRQs. Polling calls shared handlers for eligible descriptors until a handler claims the interrupt.

## Dependencies
The code depends on jiffies/timers, raw descriptor locks, IRQ settings helpers, generic IRQ event handling, module parameters, CPU ID helpers, and descriptor iteration. PREEMPT_RT disables `irqfixup` and `irqpoll` boot options because polling shared handlers from these contexts is not supported there.

## Integration Points
IRQ flow handlers call `note_interrupt()` after `handle_irq_event()`. `/proc/irq/<irq>/spurious` in `proc.c` exposes the counters maintained here. Boot parameters allow administrators to enable misroute fixup or polling for problematic hardware. The PM and resend paths indirectly observe state such as pending or disabled descriptors.

## Risks
Misroute polling invokes shared handlers outside the original hardware line, so it is restricted to shared, non-timer, non-percpu, non-nested, non-polled descriptors. Threaded IRQ accounting is intentionally delayed by one hard interrupt and can misattribute edge cases, but avoids racing threaded handlers. Disabling an IRQ after a high unhandled ratio can hide a real device if the driver is slow or broken. `irqfixup` and `irqpoll` can significantly affect performance.

## Test/Build Signals
Build coverage depends on timers, module parameters, and PREEMPT_RT option behavior. Runtime signals include "nobody cared" diagnostics for stuck lines, `/proc/irq/<irq>/spurious` counter changes, timer-based polling of spurious-disabled IRQs, `irqfixup`/`irqpoll` boot messages, and absence of repeated bogus `irqreturn_t` warnings from drivers.
