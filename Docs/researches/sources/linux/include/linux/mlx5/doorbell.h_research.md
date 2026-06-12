# Research: sources/linux/include/linux/mlx5/doorbell.h

## Purpose
This header defines mlx5 BlueFlame/CQ doorbell offsets and a small helper for writing 64-bit doorbells to MMIO.

## Important APIs/Data Structures
Constants `MLX5_BF_OFFSET` and `MLX5_CQ_DOORBELL` name MMIO offsets. `mlx5_write64()` writes two big-endian 32-bit words to an MMIO destination, using a raw 64-bit write on 64-bit builds and two raw 32-bit writes on 32-bit builds.

## Control Flow
Callers prepare two doorbell words, perform any required memory ordering outside this helper, then call `mlx5_write64()`. The function selects the write sequence at compile time based on `BITS_PER_LONG`.

## Dependencies
It relies on kernel MMIO primitives, endian-tagged `__be32`, `void __iomem`, and `BITS_PER_LONG` from normal include context. The header itself does not include those dependencies directly.

## Integration Points
CQ arming and send/BlueFlame paths use this helper to notify mlx5 hardware after updating host-visible queue state.

## Risks
Unlike mlx4, this helper does not lock on 32-bit systems; callers must protect 32-bit two-word writes when atomicity matters. Missing barriers before doorbells can lead to hardware seeing stale queue state.

## Test/Build Signals
Builds on 32-bit and 64-bit architectures validate both branches. Runtime signals include reliable CQ arming, send queue ringing, no interleaved 32-bit doorbells, and stable operation under high queue notification rates.
