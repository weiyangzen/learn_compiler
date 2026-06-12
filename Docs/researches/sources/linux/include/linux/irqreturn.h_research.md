# Research: sources/linux/include/linux/irqreturn.h

## Purpose
This header defines the standard return type for interrupt handlers.

## Important APIs and Data Structures
`enum irqreturn` provides `IRQ_NONE`, `IRQ_HANDLED`, and `IRQ_WAKE_THREAD`. `irqreturn_t` aliases the enum, and `IRQ_RETVAL(x)` converts a boolean handled condition into `IRQ_HANDLED` or `IRQ_NONE`.

## Control Flow
Interrupt action handlers return these values to the generic IRQ core. The core uses them for spurious-interrupt accounting and to decide whether a threaded IRQ handler should be woken.

## Dependencies
The header has no external dependencies.

## Integration Points
It is included by driver interrupt handlers and generic IRQ code that records handler outcomes.

## Risks
Returning `IRQ_HANDLED` for unrelated interrupts can hide sharing bugs; returning `IRQ_NONE` for real interrupts can trigger spurious interrupt mitigation. `IRQ_WAKE_THREAD` requires a configured threaded handler.

## Test/Build Signals
Runtime tests should cover shared IRQ handlers, threaded IRQ wakeups, and spurious interrupt detection paths. Build coverage is broad because most interrupt handlers use `irqreturn_t`.
