# Research: sources/linux/drivers/media/usb/cx231xx/cx231xx-vbi.h

## Purpose

`cx231xx-vbi.h` is the local VBI interface for the cx231xx driver. It declares VBI queue operations, raw VBI geometry constants, URB sizing constants, and the VBI stream/copy helper functions implemented by `cx231xx-vbi.c`.

## Important APIs/Data Structures

- `extern struct vb2_ops cx231xx_vbi_qops` is consumed by analog-device registration.
- NTSC constants define lines 10 through 21, yielding `NTSC_VBI_LINES`.
- PAL constants define lines 6 through 23, yielding `PAL_VBI_LINES`.
- `VBI_STRIDE`, `VBI_SAMPLES_PER_LINE`, and `VBI_LINE_LENGTH` in `cx231xx.h`/video code describe the advertised raw VBI sample layout.
- `CX231XX_NUM_VBI_PACKETS` and `CX231XX_NUM_VBI_BUFS` control VBI URB allocation.
- Prototypes expose `cx231xx_init_vbi_isoc()`, `cx231xx_uninit_vbi_isoc()`, and the line-copy helpers.

No structs are defined in this header; it relies on `struct cx231xx`, `struct cx231xx_dmaqueue`, and `struct urb` from included users.

## Control Flow

The header has no direct control flow. It shapes control flow by giving `cx231xx-video.c` access to the VBI queue operations and giving `cx231xx-vbi.c` declarations for the VBI streaming and copy state machine.

## Dependencies

- It expects includers to have declarations for vb2, USB URB, and cx231xx device types. In practice `cx231xx-vbi.c` includes `cx231xx.h` before this header.
- The line counts depend conceptually on V4L2 norms because implementations choose PAL vs NTSC based on `V4L2_STD_625_50`.

## Integration Points

- `cx231xx-video.c` includes this header to install `cx231xx_vbi_qops` and to use PAL/NTSC VBI constants in VBI format ioctls.
- `cx231xx-vbi.c` uses the constants for buffer sizing, line accounting, and URB allocation.
- The VBI stream functions are called during VBI open/close and vb2 streaming lifecycle.

## Risks

- The `*_isoc` names are misleading because the current implementation uses bulk transfers for VBI.
- `VBI_STRIDE` and `VBI_SAMPLES_PER_LINE` are fixed at 1440, while implementation buffer sizing uses `dev->width * 2`; this is consistent for 720-wide capture but fragile if width handling changes.
- Constants are duplicated conceptually with VBI ioctl reporting in `cx231xx-video.c`; future changes must keep both behavior and user-visible format aligned.

## Test/Build Signals

- Compile success verifies the exported queue ops and helper prototypes match the implementation.
- Runtime format checks should confirm PAL and NTSC report the expected start/count pairs and allocate buffers large enough for both fields.
- Streaming tests should verify the configured `CX231XX_NUM_VBI_BUFS` and packet count support stable VBI capture without URB allocation failures.
