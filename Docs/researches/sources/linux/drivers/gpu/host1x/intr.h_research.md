# Research: sources/linux/drivers/gpu/host1x/intr.h

## Purpose
Declares the generic interrupt-management interface and per-IRQ data passed to hardware ISRs.

## Important APIs/data structures
`struct host1x_intr_irq_data` carries host pointer and status-register offset. Prototypes cover init/deinit/start/stop, interrupt handling, and fence add/remove operations.

## Control flow
The generic layer initializes per-syncpoint fence lists, requests hardware IRQs with `host1x_intr_irq_data`, then starts/stops threshold interrupt programming across runtime PM.

## Dependencies
Forward-declares host1x and syncpoint fence types, with concrete definitions supplied by `dev.h` and `fence.h` users.

## Integration points
Included by `dev.h`, `intr.c`, `fence.c`, and hardware ISR implementations.

## Risks
The ISR data offset must match hardware register grouping and IRQ routing; otherwise generic handling receives wrong syncpoint IDs.

## Test/build signals
Compile signal is shared use by generic and hardware interrupt layers. Runtime signal is correct syncpoint fence wakeup behavior.
