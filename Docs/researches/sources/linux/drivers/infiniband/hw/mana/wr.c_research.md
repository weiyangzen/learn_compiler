# Research: sources/linux/drivers/infiniband/hw/mana/wr.c

## Purpose
This file implements posting of send and receive work requests for kernel UD/GSI QPs and records matching shadow queue entries for completion polling.

## Important APIs/data structures
- `mana_ib_post_recv()` dispatches receive WRs by QP type.
- `mana_ib_post_send()` dispatches send WRs by QP type.
- `mana_ib_post_recv_ud()` posts receive SGEs to the UD RQ.
- `mana_ib_post_send_ud()` posts send SGEs plus AH address-vector SGE and inline `struct rdma_send_oob`.
- `MAX_WR_SGL_NUM` limits payload SGEs to two.

## Control flow
Receive posting validates shadow queue space and SGE count, converts SGEs to GDMA SGEs, posts a WQE, stores WR ID/opcode/WQE size in the receive shadow queue, advances the producer, and rings the doorbell. Send posting validates netdev, opcode, shadow queue space, and SGE count; prepends the AH DMA buffer as SGE 0, fills UD send OOB fields including PSN, remote QPN, qkey, and flags, posts the WQE, increments SQ PSN, records a send shadow entry, and rings the doorbell. Unsupported QP types return errors and set `bad_wr` for failed chained WRs.

## Dependencies
The file depends on GDMA work-request posting, MANA AH AV DMA addresses, `mana_ib_get_netdev()`, QP shadow queues, RDMA WR definitions, and registered MR lkeys.

## Integration points
`device.c` installs `.post_recv` and `.post_send`. `qp.c` creates the kernel UD/GSI queues and shadow queues. `cq.c` later completes the shadow entries into `ib_wc` records.

## Risks
Only UD/GSI WRs are supported here; RC and raw-packet userspace posting are outside this kernel path. The hard SGE limit of two payload entries must match firmware WQE sizing. The send path uses the PD local DMA lkey for the AH DMA SGE and assumes the AH was created by `ah.c`.

## Test/build signals
Build validates WQE/OOB structures and GDMA posting APIs. Runtime signals include successful GSI/UD send and receive posting, ordered completions with original WR IDs, correct `bad_wr` on failure, and no shadow queue overflow under load.
