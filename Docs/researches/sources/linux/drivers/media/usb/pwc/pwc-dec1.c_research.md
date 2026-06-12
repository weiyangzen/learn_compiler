# Research: sources/linux/drivers/media/usb/pwc/pwc-dec1.c

## Purpose
This file initializes decoder state for first-generation PWC codec devices.

## Important APIs/data structures
The only function is `pwc_dec1_init(struct pwc_device *pdev, const unsigned char *cmd)`. It writes `pdev->release` into `pdev->dec1.version`, where `dec1` is `struct pwc_dec1_private`.

## Control flow
There is no decompression flow here. When Nala mode selection detects compressed YUV, `pwc_dec1_init()` records the firmware/release version for possible decoder use.

## Dependencies
It depends on `pwc.h` for `struct pwc_device` and embedded `dec1` state.

## Integration points
`pwc-ctrl.c` calls this initializer from `set_video_mode_Nala()` for compressed Nala YUV modes. `pwc-uncompress.c` later detects codec1 compressed YUV but returns `-ENXIO` instead of decoding it.

## Risks
This is only a stub initializer; codec1 compressed decompression is not implemented in the listed files. Applications requesting YUV420 on compressed codec1 paths can hit runtime failure during buffer finish.

## Test/build signals
The build signal is successful linking with `pwc-ctrl.o`. Runtime signal is limited to codec1 mode setup; actual compressed codec1 image output should be expected to fail through `pwc_decompress()`.
