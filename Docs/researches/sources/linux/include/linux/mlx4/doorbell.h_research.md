# Research: sources/linux/include/linux/mlx4/doorbell.h

## Purpose
This header provides mlx4 doorbell offsets and an architecture-aware helper for writing 64-bit doorbells to device MMIO.

## Important APIs/Data Structures
Constants `MLX4_SEND_DOORBELL` and `MLX4_CQ_DOORBELL` name MMIO offsets. Macros `MLX4_DECLARE_DOORBELL_LOCK`, `MLX4_INIT_DOORBELL_LOCK`, and `MLX4_GET_DOORBELL_LOCK` abstract whether a spinlock is needed. `mlx4_write64()` writes two big-endian 32-bit words as a 64-bit doorbell.

## Control Flow
On 64-bit systems `mlx4_write64()` performs a raw 64-bit MMIO write and lock macros collapse to no-ops. On 32-bit systems it serializes two 32-bit MMIO writes with `spin_lock_irqsave()` and unlocks afterward.

## Dependencies
It includes types and I/O headers and uses `BITS_PER_LONG`, raw MMIO write primitives, and spinlock APIs in the 32-bit branch.

## Integration Points
CQ and send queue code use this helper after writing host doorbell records and required memory barriers. It is a low-level synchronization point between CPU memory updates and device notification.

## Risks
Doorbell writes must preserve ordering and atomicity assumptions. On 32-bit systems callers must pass a valid lock pointer obtained through the macros. On 64-bit systems the raw cast assumes correct alignment and endianness-prepared values.

## Test/Build Signals
Builds on both 32-bit and 64-bit configurations validate macro branches. Runtime signals include no missed send/CQ doorbells, no interleaved 32-bit doorbells, and stable high-rate packet/completion operation.
