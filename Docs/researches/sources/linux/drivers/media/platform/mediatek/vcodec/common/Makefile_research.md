# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/Makefile

## Purpose
Builds shared MediaTek vcodec support objects and optional debugfs support. It composes the common module from interrupt, utility, firmware abstraction, and selected firmware backend sources.

## Important APIs/Data Structures
Build variables are `mtk-vcodec-common-y` and `mtk-vcodec-dbgfs-y`. Common objects include `mtk_vcodec_intr.o`, `mtk_vcodec_util.o`, and `mtk_vcodec_fw.o`; backend objects are added for VPU and SCP configs; debugfs builds `mtk_vcodec_dbgfs.o` when `CONFIG_DEBUG_FS` is enabled.

## Control Flow
Kbuild links `mtk-vcodec-common.o` when `CONFIG_VIDEO_MEDIATEK_VCODEC` is set. Conditional blocks append backend implementations based on `CONFIG_VIDEO_MEDIATEK_VCODEC_VPU` and `CONFIG_VIDEO_MEDIATEK_VCODEC_SCP`.

## Dependencies
Depends on Kconfig symbols from `vcodec/Kconfig`. Debugfs object depends on `CONFIG_DEBUG_FS`; firmware backend objects depend on their selected transport APIs.

## Integration Points
Exports common symbols consumed by decoder and encoder modules: firmware selection/wrappers, IRQ wait helper, DMA allocation utilities, current-context helpers, and debugfs hooks.

## Risks
A missing backend object makes `mtk_vcodec_fw_select` return `-ENODEV` through inline stubs. The debugfs block is optional, so callers must use the inline no-op wrappers from the header when disabled.

## Test/Build Signals
Build signals include `mtk-vcodec-common.o` in the object list, optional `mtk_vcodec_fw_vpu.o`/`mtk_vcodec_fw_scp.o`, and optional `mtk-vcodec-dbgfs.o` when debugfs is configured.
