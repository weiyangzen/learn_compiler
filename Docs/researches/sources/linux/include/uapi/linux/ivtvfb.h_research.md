# Research: sources/linux/include/uapi/linux/ivtvfb.h

## Purpose
`ivtvfb.h` defines a small framebuffer ioctl ABI for IVTV devices, primarily to DMA a frame into the IVTV framebuffer/output path.

## Important APIs/Data Structures
The main structure is `ivtvfb_dma_frame`, which carries a user-space source pointer, destination offset, byte count, and destination stride. The primary ioctl is `IVTVFB_IOC_DMA_FRAME`, built as a private V4L2 command with payload `struct ivtvfb_dma_frame`.

## Control Flow
User space fills a frame DMA descriptor and issues the ioctl to transfer image data into the framebuffer at a requested offset and stride. The driver validates the user pointer and dimensions before programming the transfer.

## Dependencies
The header includes `<linux/compiler.h>` for `__user` and `<linux/types.h>` for fixed-width types. It also expects `BASE_VIDIOC_PRIVATE` to be available from V4L2 headers.

## Integration Points
It integrates with the IVTV framebuffer driver and video-output stack for legacy capture/output cards.

## Risks
The ioctl carries a raw user pointer and byte count, so bounds checking and stride validation are critical. It is hardware-specific and should not be treated as a generic framebuffer ABI.

## Test/Build Signals
Build tests should compile with V4L2 and framebuffer consumers. Runtime tests should issue a small valid DMA frame, reject oversized counts or invalid offsets, and verify expected errors when run on non-IVTV devices.
