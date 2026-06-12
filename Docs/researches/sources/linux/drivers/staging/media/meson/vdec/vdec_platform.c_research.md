# Research: sources/linux/drivers/staging/media/meson/vdec/vdec_platform.c

## Purpose
This file defines the per-SoC decode capability tables for the Meson VDEC driver. It maps V4L2 compressed pixel formats to decode engines, codec operation tables, firmware paths, capture formats, resolution limits, buffer counts, and dynamic-resolution flags.

## Important APIs/Data Structures
- `vdec_formats_gxbb`, `vdec_formats_gxl`, `vdec_formats_gxlx`, `vdec_formats_gxm`, `vdec_formats_g12a`, and `vdec_formats_sm1` are arrays of `struct amvdec_format`.
- Exported `const struct vdec_platform vdec_platform_*` objects pair each format array with a `VDEC_REVISION_*` value.
- `MODULE_FIRMWARE()` advertises required firmware blobs such as `meson/vdec/gxl_vp9.bin` and `meson/vdec/sm1_vp9_mmu.bin`.

## Control Flow
The file is data-driven: platform probe code elsewhere chooses one exported `vdec_platform_*`, and format enumeration/selection later consults the chosen table. Entries select `vdec_1_ops` for H.264/MPEG1/MPEG2 and `vdec_hevc_ops` for VP9 on supported generations.

## Dependencies
It depends on `vdec_platform.h`, `vdec.h`, decode-engine ops from `vdec_1.h` and `vdec_hevc.h`, and codec ops from MPEG-1/2, H.264, and VP9 codec headers. It also depends on V4L2 pixel format constants and compressed-format flags.

## Integration Points
The common VDEC driver consumes the exported platform objects via device match data. The firmware paths must match files installed in the firmware search path. Capture format choices feed V4L2 negotiation and downstream buffer allocation.

## Risks
Capability tables are easy to drift from hardware reality: max dimensions, minimum buffers, firmware names, and dynamic-resolution flags are all user-visible. VP9 support is absent from GXBB/GXLX but present on GXL/GXM/G12A/SM1; accidental table edits could expose unsupported formats. Firmware declarations must stay synchronized with table entries.

## Test/Build Signals
Compile and module link verify the referenced ops and codec symbols. Runtime validation includes V4L2 format enumeration per compatible SoC, firmware load success for each advertised compressed format, and decode tests at boundary resolutions and dynamic-resolution changes.
