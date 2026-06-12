# Research: sources/linux/drivers/media/pci/cx25821/cx25821-video.h

## Purpose
Declares the cx25821 video module API and pulls in the kernel/media headers needed by the video implementation.

## Important APIs/data structures
- `VIDEO_DEBUG` sets the compile-time debug threshold used by the local `dprintk` macro.
- `FORMAT_FLAGS_PACKED` identifies packed pixel formats.
- Extern declarations expose `cx25821_start_video_dma`, `cx25821_video_irq`, `cx25821_video_unregister`, and `cx25821_video_register`.

## Control flow
No runtime flow beyond the `dprintk` macro's conditional logging expression. The declared functions are implemented in `cx25821-video.c` and called from core setup/IRQ paths.

## Dependencies
Includes common kernel headers, `cx25821.h`, and V4L2 common/ioctl/event headers. It assumes the included driver header defines `struct cx25821_dev`, `struct cx25821_dmaqueue`, `struct cx25821_buffer`, and `struct sram_channel`.

## Integration points
`cx25821-core.c` includes this header to call video registration, unregistration, DMA IRQ handling, and to initialize video hardware paths.

## Risks
The debug macro references a `dev` identifier from the caller's local scope, so it is fragile outside functions that name the device variable exactly that way. `FORMAT_FLAGS_PACKED` is duplicated in the `.c` file.

## Test/build signals
Compilation validates that all declared types are visible and that the implementation exports matching symbols. Runtime behavior is covered by the video implementation.
