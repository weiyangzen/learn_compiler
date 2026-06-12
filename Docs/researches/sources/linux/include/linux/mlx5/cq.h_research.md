# Research: sources/linux/include/linux/mlx5/cq.h

## Purpose
This header defines mlx5 core completion-queue objects, CQE status/opcode/syndrome constants, CQ modify parameters, CQ doorbell helpers, reference helpers, and public CQ management APIs.

## Important APIs/Data Structures
`struct mlx5_core_cq` stores CQN, CQE size, doorbell records, refcount/free completion, vector/IRQ, completion and event callbacks, consumer index, tasklet context, reset notification state, EQ pointer, and UID. Enums define CQE syndromes, CQE opcodes, modify masks, resize opmods, and CQE stride encodings. APIs include CQ create/destroy/query/modify/moderation, tasklet scheduling, debug add/remove, and error CQE dumping.

## Control Flow
Consumers create a CQ, process completions via callbacks, update the consumer index doorbell, arm notifications with `mlx5_cq_arm()`, and release references through `mlx5_cq_put()`. Arming writes the host doorbell record, orders it with `wmb()`, then rings the MMIO CQ doorbell.

## Dependencies
It includes mlx5 driver definitions and refcount support. It uses mlx5 IFC bit-size macros, mlx5 doorbell writes, completions, tasklet lists, EQE types, and endian conversion.

## Integration Points
The header supports mlx5 core, Ethernet, RDMA, EQ/completion processing, CQ moderation, resize flows, and debug resource tracking.

## Risks
Doorbell ordering and consumer-index masking are critical. Reference counting must complete exactly once. CQE size/stride conversion must match device capabilities, especially 128-byte padding modes.

## Test/Build Signals
Runtime signals include successful CQ create/destroy, interrupt/completion delivery, moderation updates, CQ resize, refcounted teardown, and useful hex dumps for error CQEs.
