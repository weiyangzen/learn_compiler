# Research: sources/linux/drivers/staging/media/imx/Makefile

## Purpose
This Makefile maps `CONFIG_VIDEO_IMX_MEDIA` to the i.MX staging media object groups for common helpers, i.MX6 media core, CSI, and MIPI CSI-2 support.

## Important APIs/data structures
- `imx-media-common-objs` groups capture, common device, OF, and utility helpers.
- `imx6-media-objs` includes media device/internal subdev code plus `imx-ic-common.o`, `imx-ic-prp.o`, `imx-ic-prpencvf.o`, VDIC, and CSC/scaler.
- `imx6-media-csi-objs` groups CSI and FIM support.
- `obj-$(CONFIG_VIDEO_IMX_MEDIA)` adds all object groups and `imx6-mipi-csi2.o`.

## Control flow
kbuild builds all listed i.MX media object groups when `VIDEO_IMX_MEDIA` is selected. The IC preprocess files in this work item are linked into the `imx6-media` object.

## Dependencies
The Makefile depends on Kconfig providing `VIDEO_IMX_MEDIA` and on all named C files existing in the directory. Linked objects depend on shared symbols across the i.MX media subsystem.

## Integration points
This is the build connection between the single Kconfig option and the i.MX media controller implementation, including the IC PRP/PRPENCVF subdevices.

## Risks
All groups are built under one config symbol; link errors in any subcomponent break the entire i.MX media build. Renaming or splitting IC files requires updates here.

## Test/build signals
`make M=drivers/staging/media/imx` with `CONFIG_VIDEO_IMX_MEDIA` enabled should build all grouped objects. Link success confirms that IC ops and common i.MX media symbols resolve.
