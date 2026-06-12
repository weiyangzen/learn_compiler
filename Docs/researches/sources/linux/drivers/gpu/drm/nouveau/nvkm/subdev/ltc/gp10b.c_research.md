# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/gp10b.c

## Purpose
Implements Tegra GP10B LTC initialization, adding SoC-specific stream ID programming while reusing Pascal/Maxwell helper callbacks.

## Important APIs/Data Structures
`gp10b_ltc_init()` writes LTC count to `0x17e27c`, `0x17e000`, and `0x100800`, then writes an IOMMU stream ID to `0x160000` when `tegra_dev_iommu_get_stream_id()` succeeds. The function table includes GP102 stencil support.

## Control Flow
Common oneinit uses GP100 count discovery. Common init replays ZBC state, then GP10B init programs count registers and optional stream ID.

## Dependencies
Depends on `priv.h` and the Tegra device helper visible through the included environment. It also reuses GP100, GM107, GP102, and GF100 helper functions.

## Integration Points
Integrates Nouveau LTC with Tegra IOMMU stream identity for GP10B systems.

## Risks
The IOMMU helper branch is easy to misread: it writes the stream ID only when the helper returns success. Missing stream ID programming can break memory transactions on Tegra platforms.

## Test/Build Signals
Build signal is availability of the Tegra IOMMU helper and reused LTC helpers. Runtime signals include correct stream ID programming and functioning cache/tag operations on GP10B.
