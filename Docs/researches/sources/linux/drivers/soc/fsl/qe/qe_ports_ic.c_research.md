# Research: sources/linux/drivers/soc/fsl/qe/qe_ports_ic.c

## Purpose
This file implements a small interrupt controller for QE I/O port interrupts. It creates a 32-entry IRQ domain, controls mask/event/control registers, and cascades a parent interrupt into per-pin Linux IRQs.

## Important APIs/Data Structures
`struct qepic_data` stores the mapped register base and IRQ domain. The `qepic` irq_chip implements mask, unmask, end-of-interrupt, and set-type callbacks. Register offsets are `CEPIER`, `CEPIMR`, and `CEPICR`.

## Control Flow
`qepic_probe()` allocates driver data, maps the register resource, gets the parent IRQ, creates a 32-entry linear domain, and installs `qepic_cascade()` as the chained handler. The cascade reads pending events from `CEPIER`, finds the first set bit, maps it to a Linux IRQ, and dispatches it. The EOI path clears the event bit by writing to `CEPIER`.

## Dependencies
The file depends on platform driver APIs, IRQ domains, chained IRQ handling, and big-endian bit operations such as `in_be32()`, `out_be32()`, `setbits32()`, and `clrbits32()`. It is built with `gpio.c` under `CONFIG_QE_GPIO`.

## Integration Points
Device-tree nodes with compatible `fsl,mpc8323-qe-ports-ic` bind to this driver. GPIO or port users can receive per-port interrupts through the created IRQ domain. The parent interrupt controller invokes the chained handler.

## Risks
`qepic_cascade()` passes the result of `qepic_get_irq()` directly to `generic_handle_irq()`; if no event is pending, the helper returns `-1`, which is unsafe unless the parent only fires with a valid event. The driver supports falling-edge and both-edge/none encoding but rejects other trigger types. No remove path tears down the chained handler or IRQ domain.

## Test/Build Signals
Probe success requires a mapped resource, parent IRQ, and IRQ domain allocation. Runtime tests should verify mask/unmask, event clear, falling-edge configuration, and valid cascade dispatch for all 32 possible hardware lines.
