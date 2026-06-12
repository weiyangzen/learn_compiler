# Research: sources/linux/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg-hw.h

## Purpose

This header defines the i.MX JPEG wrapper and CAST register map, bitfield macros, hardware image-format enum, and prototypes for the low-level helper functions implemented in `mxc-jpeg-hw.c`.

## Important APIs/Data Structures

- Wrapper registers include `GLB_CTRL`, `COM_STATUS`, descriptor buffer fields, stream buffer fields, `IMGSIZE`, and `STM_CTRL`.
- CAST status/control registers cover decoder status and encoder mode, quality, thresholds, nominal frame size, and output buffer size.
- Per-slot offsets are derived with `MXC_SLOT_OFFSET(slot, offset)` for `SLOT_STATUS`, `SLOT_IRQ_EN`, buffer pointer, current descriptor, and next descriptor.
- Bit helpers decode wrapper enable/reset/start, endian mode, slot enable, current version, current slot, image format, pixel precision, config mode, frame-done, and error/ongoing state.
- `enum mxc_jpeg_image_format` maps driver fourcc categories to hardware image format IDs.

## Control Flow

The header has no executable flow, but it defines the control vocabulary for the job path in `mxc-jpeg.c`: configure descriptors, submit descriptor addresses to slots, start decode or encode, handle IRQ status, and reset/clear descriptors on errors.

## Dependencies

It includes `<linux/bitfield.h>` and then includes `mxc-jpeg.h` so helper prototypes can reference `struct mxc_jpeg_desc`. It depends on common kernel bit macros used by the included source context.

## Integration Points

`mxc-jpeg-hw.c` implements the declared functions. `mxc-jpeg.c` consumes both the register macros and helper prototypes to program hardware while keeping V4L2 queue logic separate.

## Risks

Register offsets and bit positions are hardware ABI. A wrong field mask can misprogram descriptors or misinterpret interrupt status. The header includes `mxc-jpeg.h`, while `mxc-jpeg-hw.c` also includes both headers; maintaining include guards is important to avoid circular-definition problems.

## Test/Build Signals

Build signals include successful compilation of both JPEG source files with these declarations. Runtime signals include correct hardware version detection from `GLB_CTRL_CUR_VERSION`, valid current-slot decoding from `COM_STATUS_CUR_SLOT`, and frame-done/error handling based on `SLOT_STATUS` bits.
