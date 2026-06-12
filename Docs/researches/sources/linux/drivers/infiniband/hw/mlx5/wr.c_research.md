# Research: sources/linux/drivers/infiniband/hw/mlx5/wr.c

## Purpose
This file builds and posts mlx5 send and receive work queue entries for RDMA verbs QPs, including normal data operations, UD/GSI datagrams, UMR-based MR registration/local invalidate, integrity/signature registration, and doorbell ringing.

## Important APIs/Data Structures
- `mlx5_ib_opcode[]` maps `enum ib_wr_opcode` values to mlx5 hardware opcodes.
- `mlx5r_wq_overflow()` checks SQ/RQ space with a CQ lock refresh before posting.
- Segment helpers fill mlx5 WQE pieces: remote address, Ethernet offload, datagram AV, data pointer, UMR control, mkey, inline data, BSF/signature, and PSV segments.
- `mlx5r_begin_wqe()`, `mlx5r_finish_wqe()`, and `mlx5r_ring_db()` are reusable primitives for WQE construction and doorbell submission.
- `mlx5_ib_post_send()` and `mlx5_ib_post_recv()` are the verbs-facing posting entry points.

## Control Flow
Send posting validates device state, redirects software GSI QPs, locks the SQ, then iterates the WR chain. Each WR starts with a control segment, receives fence selection, is dispatched by QP type and opcode, appends inline or SGE data segments, records WR tracking metadata, and finally rings one doorbell for the batch. Receive posting similarly locks the RQ, validates capacity and SGE count, fills scatter segments, optionally writes WQE signatures, records WR IDs, and updates the RQ doorbell record.

Integrity registration is a multi-WQE path: optional PI MR registration, signature MR UMR, and two SET_PSV WQEs. Local invalidate and normal MR registration are encoded as UMR operations with special control/mkey segments.

## Dependencies
- Includes mlx5 core QP/driver headers plus local `wr.h` and `umr.h`.
- Uses RDMA verbs structures such as `ib_send_wr`, `ib_recv_wr`, `ib_reg_wr`, `ib_sig_attrs`, and `ib_sge`.
- Depends on mlx5 queue buffer accessors, BlueFlame doorbells, mkey and UMR segment definitions, QP state fields, and GSI helpers.
- Uses kernel memory ordering primitives (`wmb`, `rmb` indirectly through helpers) and spin locks.

## Integration Points
- Called through mlx5 RDMA provider post-send/post-recv callbacks and the drain wrappers in `wr.h`.
- Interacts with MR registration code through UMR declarations in `umr.h`.
- Updates QP SQ/RQ software tracking consumed later by completion handling.
- Uses address handles produced by mlx5 AH code for UD/GSI datagram segments.

## Risks
- WQE construction crosses fragmented SQ buffers; edge handling and 16-byte alignment are critical to avoid corrupt descriptors.
- Fencing around UMR and integrity operations is subtle because later WQEs depend on previous mkey/PSV state.
- Inline data length, SGE count, unsupported atomic operations, and device internal-error state are explicit failure points.
- Doorbell ordering relies on barriers before doorbell records and BlueFlame writes.

## Test/Build Signals
- Compile coverage requires mlx5 RDMA provider objects and all referenced mlx5 segment definitions.
- Runtime signals include successful RC/UC/UD send and receive posting, MR registration and local invalidate completion, signature MR workflows, GSI fallback behavior, and no CQ errors caused by malformed WQEs.
