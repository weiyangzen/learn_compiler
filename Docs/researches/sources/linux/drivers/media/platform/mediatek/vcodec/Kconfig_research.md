# Research: sources/linux/drivers/media/platform/mediatek/vcodec/Kconfig

## Purpose
Defines Kconfig symbols for the MediaTek Vcodec driver and its firmware-backend selections. It gates decoder/encoder/common object builds on V4L2 mem2mem, MediaTek platform dependencies, IOMMU, SMI, VPU, and SCP support.

## Important APIs/Data Structures
Symbols are `VIDEO_MEDIATEK_VCODEC_SCP`, `VIDEO_MEDIATEK_VCODEC_VPU`, and user-visible tristate `VIDEO_MEDIATEK_VCODEC`. The main symbol selects vb2 DMA-contig, V4L2 mem2mem, firmware backend flags, H.264/VP9 control helpers, and media controller support.

## Control Flow
Kconfig selection determines whether the common firmware abstraction compiles SCP and/or VPU backend objects. The dependency lines also force module/built-in state compatibility with optional firmware providers to avoid link mismatches.

## Dependencies
Depends on `V4L_MEM2MEM_DRIVERS`, `MTK_IOMMU || COMPILE_TEST`, `VIDEO_DEV`, `ARCH_MEDIATEK || COMPILE_TEST`, `VIDEO_MEDIATEK_VPU || MTK_SCP`, and `MTK_SMI` with a compile-test exception.

## Integration Points
Used by the vcodec Makefiles to build common, decoder, encoder, SCP/VPU firmware backend, and debugfs objects. Driver probe later selects VPU or SCP based on devicetree properties, but only compiled backends can be instantiated.

## Risks
Incorrect dependency state can produce missing symbols or a driver that probes hardware without a usable firmware transport. The help text mentions MT8173 and MT8183 while the decoder sources support more chips, so it may be stale as platform coverage expands.

## Test/Build Signals
Build signals are `CONFIG_VIDEO_MEDIATEK_VCODEC=m/y`, generated modules `mtk-vcodec-dec` and `mtk-vcodec-enc`, and inclusion of `mtk_vcodec_fw_vpu.o` or `mtk_vcodec_fw_scp.o` according to selected backends.
