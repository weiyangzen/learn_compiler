# Research: sources/linux/drivers/scsi/fnic/fnic_res.h

## Purpose

`fnic_res.h` provides inline descriptor-construction helpers for fnic raw Ethernet/FCoE WQs, receive queues, and firmware copy-WQ requests, plus prototypes for vNIC configuration/resource management.

## Important APIs/Data Structures

- `fnic_queue_wq_desc()` builds an FCoE-encapsulated `wq_enet_desc` and posts it to a raw WQ.
- `fnic_queue_wq_eth_desc()` builds a non-FCoE Ethernet WQ descriptor.
- `fnic_queue_wq_copy_desc_icmnd_16()` posts a SCSI command (`FCPIO_ICMND_16`) with SGL, sense, CDB, LUN, D_ID, MSS, and timeout fields.
- `fnic_queue_wq_copy_desc_itmf()` posts task-management requests such as abort, terminate, and LUN reset.
- `fnic_queue_wq_copy_desc_flogi_reg()` and `fnic_queue_wq_copy_desc_fip_reg()` post firmware registration requests after FLOGI.
- `fnic_queue_wq_copy_desc_fw_reset()` posts a firmware reset request.
- `fnic_queue_wq_copy_desc_lunmap()` posts a LUN map request.
- `fnic_queue_rq_desc()` builds an RQ descriptor for receive buffers.

## Control Flow

Each helper obtains the next descriptor from the appropriate vNIC ring, fills the firmware-defined fields, performs needed byte-order conversions such as `hton24()` for FC IDs, copies variable fields like CDBs, LUN bytes, and MAC addresses, and posts the ring entry. The helpers assume callers already checked descriptor availability and hold required queue locks.

## Dependencies

The header includes vNIC WQ/RQ/copy-WQ/CQ descriptor headers, fnic I/O structures, and `fcpio.h`. It depends on descriptor encoders such as `wq_enet_desc_enc()` and `rq_enet_desc_enc()`, ring APIs like `vnic_wq_post()` and `vnic_wq_copy_post()`, and FC/FCPIO constants.

## Integration Points

`fnic_fcs.c` uses raw WQ and RQ helpers for control-frame transmit and receive buffer posting. `fnic_scsi.c` uses copy-WQ helpers for SCSI commands, aborts/terminates, LUN resets, FLOGI registration, and firmware reset. `fnic_res.c` implements the resource-management prototypes declared at the bottom.

## Risks

The helpers do not validate input sizes beyond fixed CDB zeroing/copying; callers must ensure `cdb_len <= CDB_16`, valid SGL counts, valid DMA mappings, and descriptor availability. They assume firmware layout compatibility with `struct fcpio_host_req`. Incorrect timeout, D_ID, LUN, or tag values directly affect firmware behavior and completion routing.

## Test/Build Signals

Build coverage catches descriptor-field drift. Runtime validation should include successful command posting, abort/device-reset posting, FLOGI/FIP registration, raw FCoE/FIP frame transmit, RQ receive buffer replenishment, and firmware completions returning tags that match posted request IDs.
