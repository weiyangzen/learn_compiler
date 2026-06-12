# Research: sources/linux/drivers/infiniband/ulp/srp/ib_srp.h

## Purpose
This header defines the private data model for the SRP initiator implemented by `ib_srp.c`. It collects SRP initiator constants, state enums, RDMA channel state, SCSI request metadata, information-unit buffers, and memory-registration bookkeeping.

## Important APIs/Data Structures
Important constants include path and abort timeouts, redirect status codes, default queue sizes, SRP command queue reservations, maximum pages per memory region, maximum additional CDB length, immediate-data layout, and request tag flags.

The main data structures are `struct srp_device` for one RDMA adapter, `struct srp_host` for one local RDMA port, `struct srp_target_port` for one connected SRP target, `struct srp_rdma_ch` for one RDMA communication channel, `struct srp_request` for per-SCSI-command state, `struct srp_iu` for DMA-mapped SRP information units, `struct srp_fr_desc` and `struct srp_fr_pool` for fast registration, and `struct srp_map_state` for building SRP data descriptors.

Enums describe target lifecycle (`SRP_TARGET_SCANNING`, `SRP_TARGET_LIVE`, `SRP_TARGET_REMOVED`) and IU purpose (`SRP_IU_CMD`, `SRP_IU_TSK_MGMT`, `SRP_IU_RSP`).

## Control Flow
This file has no executable control flow. Its structures define how `ib_srp.c` moves from adapter discovery to port exposure, target login, command submission, DMA mapping, completion handling, reconnect, and teardown. The layout explicitly separates hot-path channel fields, such as `free_tx`, `lock`, `req_lim`, CQs, QP, and fast-registration pool, from slower-path CM and bookkeeping fields.

## Dependencies
The header depends on Linux list, mutex, scatterlist, SCSI host/command types, RDMA verbs, IB SA, IB CM, and RDMA CM. It also depends on SRP wire structures being available indirectly through the users of this header.

## Integration Points
`ib_srp.c` is the direct consumer. The structures also bridge to the SCSI midlayer through `Scsi_Host`, `scsi_cmnd`, and command-private storage, and to RDMA core through `ib_device`, `ib_pd`, `ib_cq`, `ib_qp`, `ib_cm_id`, and `rdma_cm_id`.

## Risks
The header fixes object lifetimes and cache-sensitive layout assumptions used by the C file. Changes to hot-path fields in `struct srp_rdma_ch` or `struct srp_target_port` can affect performance or locking assumptions. Changes to memory registration metadata can corrupt request mapping if not kept synchronized with `srp_map_data()` and `srp_unmap_data()`.

## Test/Build Signals
A successful build of `ib_srp.c` is the primary validation. Runtime test signals are indirect: successful target login, SCSI command completion, task management, reconnect, and teardown all exercise these definitions.
