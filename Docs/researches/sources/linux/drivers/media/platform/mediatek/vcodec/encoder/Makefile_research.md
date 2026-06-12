# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/Makefile

## Purpose

This Makefile defines how the MediaTek V4L2 encoder driver object is built when `CONFIG_VIDEO_MEDIATEK_VCODEC` is enabled. It aggregates the encoder frontend, platform driver, power-management code, firmware interface, generic dispatch layer, and H.264/VP8 codec backends into `mtk-vcodec-enc.o`.

## Important APIs/Data Structures

- `obj-$(CONFIG_VIDEO_MEDIATEK_VCODEC) += mtk-vcodec-enc.o` ties the encoder object to the shared MediaTek vcodec Kconfig symbol.
- `mtk-vcodec-enc-y` lists constituent objects: `venc_vp8_if.o`, `venc_h264_if.o`, `mtk_vcodec_enc.o`, `mtk_vcodec_enc_drv.o`, `mtk_vcodec_enc_pm.o`, `venc_drv_if.o`, and `venc_vpu_if.o`.

## Control Flow

- Kbuild compiles each listed source file into an object and links them into the composite `mtk-vcodec-enc.o`.
- The platform driver's module entry comes from `mtk_vcodec_enc_drv.c`, while codec backend symbols are resolved from the `venc/` objects.

## Dependencies

- Depends on the parent MediaTek vcodec build selecting this directory.
- Shares the `CONFIG_VIDEO_MEDIATEK_VCODEC` gate with decoder/common vcodec components.
- Requires all listed source files to compile and provide symbols referenced across the encoder subsystem.

## Integration Points

- Connects codec-specific backend implementations to the generic encoder frontend at link time.
- Ensures the VPU interface object is present for both H.264 and VP8 backends.
- Includes PM code needed by `venc_drv_if.c` power wrappers.

## Risks

- Adding a new encoder backend requires updating this object list or dispatch references will fail at link time.
- Because the config symbol is shared with vcodec generally, build dependencies must ensure common firmware and utility objects are available elsewhere in the parent tree.
- Object order is usually not semantically important here, but missing backend objects will break extern declarations from `venc_drv_if.h`.

## Test/Build Signals

- Kernel build should produce `mtk-vcodec-enc.o` when `CONFIG_VIDEO_MEDIATEK_VCODEC=y/m`.
- Link failures for `venc_h264_if`, `venc_vp8_if`, `mtk_venc_ioctl_ops`, or `mtk_venc_m2m_ops` point to Makefile/source-list drift.
