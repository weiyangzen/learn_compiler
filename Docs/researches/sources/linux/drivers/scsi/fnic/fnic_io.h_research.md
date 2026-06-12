# Research: sources/linux/drivers/scsi/fnic/fnic_io.h

## Purpose

`fnic_io.h` defines the per-I/O data structures used by the fnic SCSI fast path, especially scatter/gather descriptor storage and `struct fnic_io_req`, the driver-private object that links a SCSI command to firmware copy-WQ requests.

## Important APIs/Data Structures

- `struct host_sg_desc` is the firmware-facing scatter/gather descriptor with little-endian DMA address and length.
- `struct fnic_dflt_sgl_list` holds 32 descriptors for common I/O.
- `struct fnic_sgl_list` holds up to 256 descriptors for larger I/O.
- `enum fnic_sgl_list_type` selects the default or max SGL mempool.
- `enum fnic_ioreq_state` names I/O lifecycle states: not initialized, command pending, abort pending, abort complete, and command complete.
- `struct fnic_io_req` stores iport/tport links, SGL pointers and DMA addresses, sense buffer DMA address, SGL count/type, firmware completion bit, remote port ID, start time, abort/device-reset completions, blk-mq tag, and the associated `struct scsi_cmnd`.

## Control Flow

`fnic_queuecommand()` allocates `struct fnic_io_req` from a mempool, fills SGL and sense DMA mappings, stores it in command private data and the per-hardware-queue `io_req_table`, and posts a firmware command descriptor. Completion, abort, device reset, cleanup, and unload paths retrieve the same object by SCSI command/tag, release DMA mappings through `fnic_release_ioreq_buf()`, and return it to the mempool.

## Dependencies

The header includes `<scsi/fc/fc_fcp.h>` and `fnic_fdls.h`, so `struct fnic_io_req` can reference `struct fnic_iport_s` and `struct fnic_tport_s`. Its fields are consumed by SCSI, FCS, and resource descriptor helpers.

## Integration Points

`fnic_main.c` creates the slab/mempool caches for `fnic_io_req`, default SGL lists, and max SGL lists. `fnic_res.h` consumes `host_sg_desc` and queues firmware descriptors that point to `sgl_list_pa` and `sense_buf_pa`. `fnic_scsi.c` owns allocation, mapping, state transitions, and completion cleanup.

## Risks

The SGL list may be aligned after allocation, so both the adjusted pointer and original allocation pointer must be preserved. DMA unmap sizes depend on `sgl_cnt` and descriptor type. `io_completed` is a one-bit state marker and does not replace the command-private state machine. Completion pointers are stack completions in error-handling paths, so they must be cleared before the waiting stack frame exits.

## Test/Build Signals

Build should validate struct users across SCSI and resource helpers. Runtime coverage should include zero-SG commands, commands with more than 32 SG entries, sense-buffer DMA mapping failures, normal completion, abort completion, device reset completion, and cleanup during adapter removal.
