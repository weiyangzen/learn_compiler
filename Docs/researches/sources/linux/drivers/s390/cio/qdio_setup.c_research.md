# Research: sources/linux/drivers/s390/cio/qdio_setup.c

## Purpose
`qdio_setup.c` allocates QDIO buffers/queues and builds the hardware-visible QIB/QDR/storage-list structures used by `qdio_establish()`.

## Important APIs and Data Structures
- Exports `qdio_alloc_buffers()`, `qdio_free_buffers()`, and `qdio_reset_buffers()`.
- Provides internal lifecycle helpers `qdio_allocate_qs()`, `qdio_free_queues()`, `qdio_setup_irq()`, `qdio_shutdown_irq()`, `qdio_setup_get_ssqd()`, `qdio_setup_ssqd_info()`, `qdio_print_subchannel_info()`, `qdio_setup_init()`, and `qdio_setup_exit()`.
- Uses `struct qdio_q`, `struct qdio_irq`, QIB/QDR descriptors, SLIB/SL/SLSB storage lists, and a `kmem_cache` for queue objects.

## Control Flow
- Buffer allocation assigns a page at each `QBUFF_PER_PAGE` boundary and derives intra-page buffer pointers for the rest.
- Queue allocation creates cache objects and a page for SLIB/SL, then records max input/output queue counts.
- Setup resets queue objects, links storage lists, fills SBAL DMA addresses, builds QIB/QDR descriptors, records handlers and queue counts, and installs `qdio_int_handler()` as the CCW device handler.
- SSQD helpers issue CHSC, validate capability/validity flags and subchannel number, and enable QEBSM when facility bits and QIB request flags allow it.
- Shutdown restores the original CCW handler and clears the interrupt parameter.

## Dependencies
- Depends on QDIO private types, s390 public QDIO structures, CHSC SSQD/SAD data, EBCDIC conversion for QIB device names, CCW device SCHID helpers, and kmem cache allocation.

## Integration Points
- Called by `qdio_main.c` during module init, allocate/free, establish, shutdown, and SSQD query.
- Populates structures consumed directly by hardware establish queue commands.
- Debug and log output report thin interrupt, QEBSM, priority, TDD, and SIGA requirements.

## Risks
- Queue storage-list layout is hardware-visible; wrong DMA address, list chaining, or key fields can break all QDIO I/O.
- `qdio_free_queues()` assumes queue pointers are valid for the recorded max counts; partial allocation cleanup must keep those counts accurate.
- Handler replacement must be restored exactly once during shutdown to avoid dispatching non-QDIO interrupts to QDIO code.

## Test/Build Signals
- Build validates QDIO public structures, CHSC descriptors, and cache alignment.
- Tests should verify buffer allocation/free for multiple pages, queue allocation cleanup on failure, QIB/QDR descriptor contents, SSQD validation failures, QEBSM enable/disable decisions, handler installation/restoration, and printed subchannel feature flags.
