# Research: sources/linux/drivers/soc/mediatek/mtk-mmsys.c

## Purpose
This file implements the common MediaTek MMSYS platform driver. It registers SoC-specific clock and DRM child devices, exports display path routing helpers, provides VDO/VPP configuration helpers, and optionally exposes an MMSYS reset controller.

## Important APIs/Data Structures
`struct mtk_mmsys` stores MMIO registers, driver data, child platform devices, reset state, and optional CMDQ base information. SoC-specific `struct mtk_mmsys_driver_data` instances select clock driver names, route tables, reset offsets, reset tables, VPP flags, and mixer VSYNC defaults. Exported APIs include `mtk_mmsys_ddp_connect()`, `mtk_mmsys_ddp_disconnect()`, mixer/HDR/merge helpers, DPI format configuration, VPP resize merge/DCM helpers, and reset-controller operations.

## Control Flow
Probe allocates state, maps MMSYS registers, registers a reset controller if reset data exists, optionally reads CMDQ client register data, registers the SoC clock platform device, and registers a `mediatek-drm` child unless the node is VPPSYS. Route helpers scan the active route table and write matching masked fields, through CMDQ when possible. Reset operations assert by clearing bits and deassert by setting bits, with optional reset-ID remapping through a reset table.

## Dependencies
The driver depends on MMIO, platform devices, device tree matching, reset-controller support, CMDQ helpers, and the many SoC route headers in this directory.

## Integration Points
It binds numerous compatibles from MT2701 through MT8365 and registers child clock and DRM devices. MediaTek DRM calls the exported route/config helpers, while reset consumers use the reset-controller interface.

## Risks
Route programming is linear and applies every matching entry, so duplicate routes are intentional but require careful table ordering and masks. Child device registration failure handling is manual. VPPSYS nodes intentionally skip DRM child registration, so incorrect `is_vppsys` data would create or omit DRM devices incorrectly.

## Test/Build Signals
Build under `CONFIG_MTK_MMSYS`. Runtime signals include successful register mapping, clock child creation, DRM child creation for VDOSYS/MMSYS nodes, reset-controller registration where expected, and correct display routing with and without CMDQ properties.
