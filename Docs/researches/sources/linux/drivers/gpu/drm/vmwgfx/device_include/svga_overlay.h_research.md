# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/svga_overlay.h

## Purpose
This header defines legacy VMware SVGA video-overlay formats and escape payloads for setting overlay registers and flushing overlay streams.

## Important APIs/data structures
- `VMWARE_FOURCC_YV12`, `VMWARE_FOURCC_YUY2`, and `VMWARE_FOURCC_UYVY` define supported overlay pixel formats.
- `SVGAOverlayFormat` maps overlay format IDs to those FourCC values.
- `SVGA_ESCAPE_VMWARE_VIDEO`, `SVGA_ESCAPE_VMWARE_VIDEO_SET_REGS`, and `SVGA_ESCAPE_VMWARE_VIDEO_FLUSH` define video escape commands.
- `SVGAEscapeVideoSetRegs`, `SVGAEscapeVideoFlush`, `SVGAFifoEscapeCmdVideoBase`, `SVGAFifoEscapeCmdVideoFlush`, `SVGAFifoEscapeCmdVideoSetRegs`, and `SVGAFifoEscapeCmdVideoSetAllRegs` define escape payload layouts.

## Control flow
There is no executable flow. Runtime code fills the relevant escape struct with a stream or overlay ID and register/value pairs, then sends it through SVGA escape command submission.

## Dependencies
The header includes `svga_reg.h` for integer aliases and `SVGA_VIDEO_NUM_REGS`. It is wrapped for C++ consumers with `extern "C"`.

## Integration points
vmwgfx overlay code uses these definitions when programming legacy overlay streams through SVGA FIFO escapes rather than modern KMS planes.

## Risks
The `items[1]` flexible-style payloads require callers to allocate enough trailing space for the actual register count. Format support is limited to the listed YUV FourCCs. Escape IDs and packed layouts are ABI-sensitive.

## Test/build signals
Build signals include successful inclusion with `svga_reg.h`. Runtime signals include successful overlay register updates, flush commands, and correct handling of all `SVGA_VIDEO_NUM_REGS` register payloads.
