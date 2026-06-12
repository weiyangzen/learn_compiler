# Research: sources/linux/drivers/soc/fsl/qe/qe_ic.c

## Purpose
This file implements the QUICC Engine interrupt controller driver. It maps QE interrupt sources into a Linux IRQ domain, provides mask/unmask operations, reads high and low priority vectors, and installs chained handlers for parent IRQs.

## Important APIs/Data Structures
`struct qe_ic` stores the mapped register base, IRQ domain, IRQ chip, and parent high/low IRQs. `struct qe_ic_info` describes each supported hardware source's mask bit, mask register, priority code, and priority register. The `qe_ic_irq_chip` provides mask, unmask, and mask-ack behavior.

## Control Flow
`qe_ic_init()` maps registers, captures parent IRQs, chooses separate high/low chained handlers or a muxed handler, creates a linear 64-entry IRQ domain, clears CICR, and installs chained handlers. Domain mapping rejects out-of-range or reserved sources, then assigns the QEIC chip and `handle_level_irq`. Cascade handlers read either `CIVEC` or `CHIVEC`, translate the source through the IRQ domain, and call `generic_handle_irq()`.

## Dependencies
The file depends on platform resources, device tree IRQ/domain APIs, big-endian MMIO, Linux generic IRQ handling, raw spinlocks, and QE interrupt-controller register layout. It is built as part of the core `CONFIG_QUICC_ENGINE` object set.

## Integration Points
QE client devices reference the QE interrupt controller in device tree and receive Linux IRQs through this domain. The parent interrupt controller delivers one or two IRQ lines into the chained handlers. `Kconfig` and the Makefile include this file when QUICC Engine support is enabled.

## Risks
Only sources with nonzero `qe_ic_info[hw].mask` are mappable; missing table entries make valid hardware interrupts unusable. The mask path uses `mb()` rather than readback to reduce spurious interrupts, which is performance-conscious but still hardware-ordering-sensitive. The muxed handler unconditionally calls parent `irq_eoi`, unlike low/high handlers that check for it.

## Test/Build Signals
Probe success requires a memory resource, at least a low parent IRQ, and successful domain creation. Runtime signals include correct mapping of one- or two-cell IRQ specs, successful mask/unmask behavior, and no invalid hardware IRQ mapping errors.
