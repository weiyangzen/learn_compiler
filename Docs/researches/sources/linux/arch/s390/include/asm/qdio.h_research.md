# Research: sources/linux/arch/s390/include/asm/qdio.h

## Purpose

Defines the queueing-direct-I/O descriptor layouts, queue metadata, and callback contracts used by s390 channel-attached devices.

## Important APIs/Data Structures

- Primary data structures: `struct qdesfmt0`, `struct qdr`, `struct qib`, `struct slibe`, `struct qaob`, `struct slib`, ....
- Key macros/constants: `__QDIO_H__`, `QDIO_MAX_QUEUES_PER_IRQ`, `QDIO_MAX_BUFFERS_PER_Q`, `QDIO_MAX_BUFFERS_MASK`, `QDIO_BUFNR(num)`, `QDIO_MAX_ELEMENTS_PER_BUFFER`, `QDIO_QETH_QFMT`, `QDIO_ZFCP_QFMT`, ....
- Callable helpers or declarations: `void`, `qdio_alloc_buffers`, `qdio_free_buffers`, `qdio_reset_buffers`, `qdio_activate`, `qdio_start_irq`, ....
- Direct dependencies pulled into the interface: `<linux/interrupt.h>`, `<asm/dma-types.h>`, `<asm/ccwdev.h>`, `<asm/cio.h>`.

## Control Flow

The file mainly declares call boundaries rather than implementing them. Callers include the header to obtain prototypes or small wrappers, then transfer control into out-of-line s390 subsystem code elsewhere.

## Dependencies

It directly depends on `<linux/interrupt.h>`, `<asm/dma-types.h>`, `<asm/ccwdev.h>`, `<asm/cio.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

The header sits in the s390 channel-I/O ecosystem. It is consumed by code that talks to subchannels, channel paths, DASD or console-style devices, and its layouts must match the hardware and ioctl protocols exactly.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. The source itself is 365 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
