# Research: sources/linux/drivers/media/usb/usbtv/usbtv.h

## Purpose
This header defines the shared constants, packet decoding helpers, data structures, and cross-file function prototypes for the USBTV007 audio/video driver.

## Important APIs/data structures
Hardware constants define video endpoint `0x81`, audio endpoint `0x83`, register base `0xc000`, vendor request IDs, isochronous transfer counts, image chunk sizing, and audio buffer sizing. Packet macros `USBTV_MAGIC_OK()`, `USBTV_FRAME_ID()`, `USBTV_ODD()`, and `USBTV_CHUNK_NO()` decode big-endian chunk headers. `struct usbtv_norm_params` stores TV norm dimensions, `struct usbtv_buf` wraps a vb2 video buffer, and `struct usbtv` is the per-device object shared by core, video, and audio code.

## Control flow
The header itself has no executable control flow, but it defines the ownership model used by all USBTV files. `usbtv-core.c` allocates and populates `struct usbtv`; `usbtv-video.c` consumes the video fields for V4L2/vb2/URB streaming; `usbtv-audio.c` consumes the ALSA fields for PCM capture and the audio bulk URB.

## Dependencies
It includes Linux module/slab/USB headers, V4L2 device/control headers, and videobuf2 V4L2/vmalloc headers. Audio-specific structure pointers are forward-used through included kernel headers and the C files' ALSA includes.

## Integration points
The prototypes connect the driver pieces: `usbtv_set_regs()` for shared register writes, video init/free, audio init/free, and audio suspend/resume. The `struct usbtv` fields are the integration contract between USB probe/disconnect, video streaming, ALSA trigger work, and V4L2 release reference counting.

## Risks
The shared structure is accessed from process context, workqueue context, and URB completion context, so field ownership and locking are implicit in the individual C files. Chunk constants and header macros encode device ABI assumptions; any mismatch corrupts frame assembly or audio parsing. The common `udev` pointer is also used as a disconnect sentinel.

## Test/build signals
Build signals include all three USBTV C files compiling against this header without missing structure members or prototypes. Runtime signals are indirect: correct endpoint use, proper frame header decoding, expected buffer sizes, and clean coordination between audio and video paths.
