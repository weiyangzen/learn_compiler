# Research: sources/linux/drivers/media/common/saa7146/Kconfig

## Purpose
This Kconfig fragment defines the common SAA7146 media driver options: the base PCI/I2C core and the optional V4L2 video/VBI layer.

## Important APIs/Data Structures
- `VIDEO_SAA7146` is a tristate base option depending on `I2C` and `PCI`.
- `VIDEO_SAA7146_VV` is a tristate video/VBI option depending on `VIDEO_DEV`.
- `VIDEO_SAA7146_VV` selects `VIDEOBUF2_DMA_SG` and `VIDEO_SAA7146`.

## Control Flow
There is no runtime control flow. Kconfig resolution decides whether the SAA7146 core object and video/VBI helper object can be built into the kernel or as modules.

## Dependencies
- Depends on media Kconfig infrastructure, PCI, I2C, V4L2 core, and vb2 DMA scatter-gather support.

## Integration Points
Board-specific drivers select or depend on these symbols to reuse the common PCI, I2C, V4L2, DMA, and buffer logic in the SAA7146 directory.

## Risks
- `VIDEO_SAA7146_VV` selects the base core automatically, so disabling the base symbol directly may not remove it when video support is enabled.
- Missing `VIDEOBUF2_DMA_SG` would break the queue setup used by `saa7146_fops.c`, `saa7146_video.c`, and `saa7146_vbi.c`.

## Test/Build Signals
- Build signal: enabling `VIDEO_SAA7146` should build `saa7146.o`; enabling `VIDEO_SAA7146_VV` should build both core and `saa7146_vv.o`.
- Dependency signal: configurations lacking PCI/I2C or V4L2 should not expose the corresponding options.
