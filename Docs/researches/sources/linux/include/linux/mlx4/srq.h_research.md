# Research: sources/linux/include/linux/mlx4/srq.h

## Purpose
This header defines the mlx4 shared receive queue next-segment layout and declares SRQ lookup.

## Important APIs/Data Structures
`struct mlx4_wqe_srq_next_seg` stores the next WQE index and reserved words in the hardware SRQ WQE format. `mlx4_srq_lookup()` resolves an SRQ number to a `struct mlx4_srq` for a given device.

## Control Flow
The header itself has no executable logic. SRQ users rely on the WQE next-segment layout when managing receive queue chains, and event/completion paths can look up SRQ objects by SRQN.

## Dependencies
It relies on `struct mlx4_dev` and `struct mlx4_srq` definitions from surrounding mlx4 includes, typically `device.h`, and uses fixed-width and big-endian integer types.

## Integration Points
It integrates SRQ WQE layout with mlx4 QP receive paths, SRQ allocation/query/arm APIs declared in `device.h`, and async SRQ event handling.

## Risks
The next-segment layout must match firmware expectations exactly; corrupt `next_wqe_index` values can break the SRQ free-list. Lookup callers must handle missing or concurrently destroyed SRQs.

## Test/Build Signals
Build coverage comes from mlx4 RDMA code using SRQs. Runtime signals include successful SRQ allocation, receive posting, SRQ limit events, lookup during events, and clean SRQ teardown.
