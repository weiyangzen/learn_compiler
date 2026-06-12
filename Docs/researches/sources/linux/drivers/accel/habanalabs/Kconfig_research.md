# Research: sources/linux/drivers/accel/habanalabs/Kconfig

## Purpose
- Declares the top-level HabanaLabs accelerator driver config and the optional NVMe direct-I/O extension.

## Important APIs/Data Structures
- Main symbol: `CONFIG_DRM_ACCEL_HABANALABS`.
- Optional feature: `CONFIG_HL_HLDIO`.
- Dependencies include `DRM_ACCEL`, `X86 && X86_64`, `PCI`, `HAS_IOMEM`, and for HLDIO also `PCI_P2PDMA` and `BLOCK`.
- Selects `GENERIC_ALLOCATOR`, `HWMON`, `DMA_SHARED_BUFFER`, `CRC32`, and `FW_LOADER`.

## Control Flow
- This file controls build-time inclusion of the entire HabanaLabs stack and conditionally exposes the HLDIO feature block when the base driver is enabled.

## Dependencies
- Consumed by Kconfig and the local Makefile hierarchy.

## Integration Points
- Gates all Habana common, Goya, Gaudi, and Gaudi2 object lists, plus the optional peer-to-peer direct-I/O module.

## Risks
- Incorrect dependency or select logic would surface later as missing infrastructure during build or unsupported runtime configurations.

## Test/Build Signals
- Build signals: the main HabanaLabs module and optional HLDIO support appear only under matching configs.
- Runtime signals: none directly; this is configuration metadata.
