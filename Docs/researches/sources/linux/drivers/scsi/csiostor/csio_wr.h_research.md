# Research: sources/linux/drivers/scsi/csiostor/csio_wr.h

## Purpose
`csio_wr.h` defines the queue, DMA, SGE, and generic I/O request types used by the Chelsio FCoE work-request module. It is the shared contract between queue management, SCSI command construction, mailbox queue configuration, and interrupt completion handling.

## Important APIs/Data Structures
- Queue parameter structures `csio_iq_params` and `csio_eq_params` mirror firmware mailbox fields for ingress and egress queue allocation.
- `struct csio_dma_buf` describes coherent DMA buffers with list linkage, virtual address, DMA address, and length.
- `struct csio_ioreq` is the generic request container: state machine, IQ/EQ indices, SGE count, timeout, data direction, response DMA buffer, WR/driver status, lnode/rnode, callback, scratch fields, generic list, firmware handle, DDP copy flag, and completion.
- `struct csio_q` is common queue metadata with type, indices, fixed WR size, DMA base/wrap pointers, owner, physical address, port, size, type-specific union, and queue stats.
- `struct csio_wrm` owns all queue objects, firmware queue-ID bases, an IQ interrupt map, next-free queue index, and cached SGE parameters.
- Inline/macros expose queue fields and firmware status extraction through `csio_wr_status()`.

## Control Flow
The header itself does not implement algorithms, but its types define the control flow used in `csio_wr.c` and `csio_scsi.c`. Callers allocate queue metadata through the WR module, then store queue indices in `csio_ioreq`. Submission paths reserve an egress WR slot, fill firmware WR structures, issue the queue doorbell, and later receive completions through ingress queues. Queue access macros keep these paths compact and avoid repeating `hw->wrm.q_arr[idx]` traversal.

## Dependencies
- Kernel cacheline, DMA, list, and completion types through local and included headers.
- Local `csio_defs.h`, base firmware definitions in `t4fw_api.h`, and storage firmware definitions in `t4fw_api_stor.h`.
- `struct csio_hw`, `struct csio_lnode`, `struct csio_rnode`, and `struct csio_mb` are forward-declared or referenced as integration types.

## Integration Points
- Included by `csio_scsi.h` for `csio_ioreq` and DMA buffer access.
- Public WR functions are consumed by SCSI, hardware setup, interrupt handling, and teardown code.
- Queue ID macros bridge driver queue indices with firmware-assigned physical/logical queue IDs.
- `iq_handler_t` lets queue processing dispatch completions to module-specific handlers without embedding SCSI-specific logic in the WR module.

## Risks
- Heavy macro use provides no bounds checking; invalid queue indices will dereference `q_arr` directly.
- `struct csio_ioreq` scratch fields are generic and require disciplined ownership by users such as the SCSI module.
- The `csio_q_iq_to_flid` macro references `__iq_qidx`, which is not one of its parameters and appears unusable as written.
- Queue ID fields are 16-bit in places while firmware parameters can be wider; truncation must be intentional and safe for supported hardware.

## Test/Build Signals
- Header build coverage should catch struct layout dependencies and macro syntax, but only if all macros are exercised.
- Static analysis should specifically inspect queue-index macros, the suspicious `csio_q_iq_to_flid` macro, and `struct csio_ioreq` cacheline/lifetime use.
- Runtime validation comes from successful queue creation, WR submission, ingress completion dispatch, and clean teardown without leaked DMA buffers.
