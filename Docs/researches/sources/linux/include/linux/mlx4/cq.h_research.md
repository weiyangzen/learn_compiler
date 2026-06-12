# Research: sources/linux/include/linux/mlx4/cq.h

## Purpose
This header defines mlx4 completion-queue entry layouts, CQ status/error bit meanings, and inline helpers for arming CQs and updating consumer indexes.

## Important APIs/Data Structures
`struct mlx4_cqe`, `struct mlx4_err_cqe`, and `struct mlx4_ts_cqe` model normal, error, and timestamped CQEs. Enums define VLAN/tunnel flags, owner/send/opcode masks, error syndromes, packet status bits, and CQ doorbell request modes. Public APIs include `mlx4_cq_modify()` and `mlx4_cq_resize()`.

## Control Flow
Completion handling reads CQEs, decodes owner/opcode/status, advances `cons_index`, writes `set_ci_db`, and arms notification by writing both the host doorbell record and MMIO CQ doorbell. `mlx4_cq_arm()` uses `wmb()` before ringing MMIO to order host-memory updates.

## Dependencies
It includes types, Ethernet UAPI constants, mlx4 device definitions, and mlx4 doorbell helpers. It relies on endian conversion and MMIO access primitives supplied by kernel headers.

## Integration Points
It is used by mlx4 Ethernet and RDMA completion paths, interrupt moderation, CQ resize logic, timestamp processing, and low-level doorbell writes through `mlx4_write64()`.

## Risks
CQE fields are hardware-endian and bit-packed; incorrect masks or missing barriers can cause missed completions. Timestamped CQEs are packed and must match firmware layout. Doorbell locking differs by architecture through the doorbell helper.

## Test/Build Signals
Runtime signals include stable NAPI/RDMA completions, no CQ overruns, correct checksum/tunnel status interpretation, successful CQ moderation/resize, and no missed interrupts after arm/set-CI operations.
