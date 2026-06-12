# Research: sources/linux/drivers/media/usb/pwc/pwc-misc.c

## Purpose
This file provides shared PWC image-size data and basic per-device construction defaults.

## Important APIs/data structures
It defines `pwc_image_sizes[PSZ_MAX][2]`, `pwc_get_size(struct pwc_device *, int width, int height)`, and `pwc_construct(struct pwc_device *)`.

## Control flow
`pwc_get_size()` scans from largest to smallest supported size in `pdev->image_mask`, returning the largest mode that fits the requested dimensions, then falls back to the smallest supported mode. `pwc_construct()` initializes `image_mask`, USB video-control interface, endpoint, and frame header/trailer sizes based on codec family.

## Dependencies
The file depends on `pwc.h` for device structure, size enum constants, codec-family macros, and ToUCam header/trailer size constants.

## Integration points
`usb_pwc_probe()` calls `pwc_construct()` after assigning `pdev->type`. `pwc-ctrl.c` and `pwc-v4l.c` use `pwc_get_size()` and `pwc_image_sizes` for mode selection, format negotiation, frame-size enumeration, and buffer sizing.

## Risks
Incorrect image masks or endpoints would select unsupported modes or wrong USB endpoints. `pwc_get_size()` assumes every constructed device has at least one supported size bit set.

## Test/build signals
Runtime signals include correct supported frame-size enumeration, default mode setup, and successful streaming on endpoint/interface combinations chosen for codec1, codec2, and codec3 devices.
