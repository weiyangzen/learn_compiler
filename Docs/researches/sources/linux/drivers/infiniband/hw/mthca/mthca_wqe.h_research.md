# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_wqe.h

## Purpose
This header defines MTHCA work queue element segment layouts and helper functions for filling data segments. It is the shared hardware-format contract for QP and SRQ posting.

## Important APIs and Data Structures
Constants define next-segment flags, invalid lkey value, and maximum WQEs per doorbell batch. Segment structures include `mthca_next_seg`, `mthca_tavor_ud_seg`, `mthca_arbel_ud_seg`, `mthca_bind_seg`, `mthca_raddr_seg`, `mthca_atomic_seg`, `mthca_data_seg`, and `mthca_mlx_seg`. Helpers are `mthca_set_data_seg()` and `mthca_set_data_seg_inval()`.

## Control Flow
Posting code constructs WQEs by placing a next segment first, optional transport/opcode-specific segments next, and one or more data segments last. The helper functions convert `ib_sge` fields into big-endian hardware format or write a sentinel invalid data segment to terminate receive scatter lists.

## Dependencies
The header depends on Linux integer types and RDMA scatter-gather types made available through including translation units.

## Integration Points
`mthca_qp.c` uses every segment type to post send/receive WQEs and special MLX headers. `mthca_srq.c` uses next/data segments and invalid lkeys for SRQ receive WQEs.

## Risks
These structures mirror device ABI and must not be reordered or padded unexpectedly. Flag bits are encoded directly into hardware descriptors. The invalid-lkey sentinel is relied on by receive paths when fewer SGEs are posted than the queue maximum.

## Test and Build Signals
Compile coverage comes from QP and SRQ posting code. Runtime signals include valid completions for send, RDMA, atomic, UD, MLX special QP, and receive operations without local protection errors caused by malformed WQEs.
