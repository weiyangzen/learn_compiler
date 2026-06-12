# Research: sources/linux/drivers/tty/hvc/hvc_irq.c

## Purpose
This file provides reusable IRQ notification callbacks for HVC backends that can signal input/output readiness through an interrupt.

## Important APIs/data structures
It exports `notifier_add_irq()`, `notifier_del_irq()`, and `notifier_hangup_irq()`. The interrupt handler is `hvc_handle_interrupt()`, which receives the `hvc_struct` as `dev_instance` and calls `hvc_poll()`.

## Control flow
When a backend's `hv_ops.notifier_add` points to `notifier_add_irq`, tty open requests the IRQ and sets `hp->irq_requested`. On interrupt, the handler polls that HVC instance; if polling reports more work, it wakes `khvcd` through `hvc_kick()`. Close or hangup frees the IRQ if it was requested.

## Dependencies
It depends on Linux interrupt APIs and `hvc_console.h`. It uses `hp->flags` for `request_irq()` flags, allowing backends to choose shared IRQ behavior.

## Integration points
OPAL, VIO, Xen, and similar IRQ-capable HVC backends can reference these callbacks in their `hv_ops`. It keeps IRQ setup out of backend-specific files when no custom notification behavior is required.

## Risks
Passing IRQ `0` disables IRQ mode and leaves polling behavior in place. The handler always returns `IRQ_HANDLED`, which is intentional because `khvcd` checks all devices but can hide unexpected shared interrupt sources if the backend flags are wrong.

## Test/build signals
Compile success requires exported symbols matching header declarations. Runtime signals include successful `request_irq`, `hp->irq_requested` transitions, interrupt-triggered `hvc_poll()`, and no leaked IRQs after tty close or hangup.
