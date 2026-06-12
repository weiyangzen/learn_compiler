# Research: sources/linux/drivers/s390/cio/io_sch.h

## Purpose
`io_sch.h` defines private data structures for s390 I/O subchannels and CCW devices. It is the shared contract for device FSM, request handling, SENSE ID, path verification, status accumulation, QDIO attachment, timers, DMA state, and subchannel private storage.

## Important APIs and Data Structures
- Defines `struct io_subchannel_private`, including `union orb`, child `ccw_device`, option bits, and DMA area pointer/address.
- Defines `struct ccw_request` with channel program, timeout, retry, path mask, callbacks, state fields, and delayed return code.
- Defines `struct senseid`, `enum cdev_todo`, `struct ccw_device_dma_area`, and `struct ccw_device_private`.
- Provides `to_io_private()`, `set_io_private()`, `sch_get_cdev()`, and `sch_set_cdev()`.

## Control Flow
- Header-only inline helpers retrieve or assign the CCW child device for a subchannel.
- The remaining structures are consumed by C files that implement recognition, online/offline handling, request execution, and device-driver callbacks.

## Dependencies
- Depends on s390 `schid`, CCW device, IRQ, CSS, and ORB definitions.
- Couples CIO internals to QDIO through the `struct qdio_irq *qdio_data` pointer.

## Integration Points
- `device_fsm.c`, `device_id.c`, `device_pgid.c`, `device_status.c`, `device_ops.c`, and QDIO code all rely on these private fields.
- The DMA area supplies stable CCWs and buffers for internal SENSE/SNID/SPGID/IRB operations.
- Todo work coordinates deferred registration, unregister, rebinding, and CMF enablement.

## Risks
- Packed bitfields and alignment attributes are architecture-sensitive; layout changes can break hardware ORB/request semantics.
- Many fields are shared across interrupt, timer, and process contexts, so lock discipline is external to the structure definitions.
- The private structure is broad and cross-cutting; adding fields or changing semantics has high blast radius.

## Test/Build Signals
- Build checks should cover all files that include this header, especially packed/aligned layout on s390.
- Runtime validation is indirect: successful device recognition, path verification, basic sense, QDIO setup, and online/offline transitions all exercise these structures.
