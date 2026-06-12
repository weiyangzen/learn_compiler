# Research: sources/linux/drivers/media/pci/ivtv/ivtv-vbi.c

## Purpose
Processes vertical blanking interval data for ivtv capture and output. It converts raw/sliced VBI formats, builds MPEG private stream VBI payloads, writes sliced VBI to the TV encoder, and services deferred VBI output updates.

## Important APIs/Data Structures
Public functions are `ivtv_write_vbi_from_user`, `ivtv_process_vbi_data`, `ivtv_disable_cc`, and `ivtv_vbi_work_handler`. Important data includes `struct vbi_info`, `struct v4l2_sliced_vbi_data`, `struct vbi_cc`, `struct vbi_vps`, VBI frame buffers, WSS/VPS/CC payload queues, and stream type identifiers.

## Control Flow
Capture processing byte-swaps firmware data, compresses raw lines or decodes sliced lines through the video subdevice, stores sliced data in buffers, and optionally packages it for MPEG insertion. Decoder reinsert processing converts ivtv private VBI blocks back to V4L2 sliced data, then queues output updates. The work handler sends WSS, VPS, and closed-caption data to the saa7127 or mirrors passthrough VBI from the input decoder.

## Dependencies
Depends on ivtv ioctl service mapping, queue buffer helpers, card/hardware calls, I2C/subdevice VBI callbacks, byte swapping, and driver flags.

## Integration Points
IRQ code calls `ivtv_process_vbi_data` after DMA. File write paths can call `ivtv_write_vbi_from_user`. Vsync IRQ scheduling calls `ivtv_vbi_work_handler`.

## Risks
VBI parsing depends on firmware SAV markers and line sizes. Misaligned MPEG VBI reinsertion needs careful byte swapping. WSS/CC fallback counters affect visible TV signaling.

## Test/Build Signals
Runtime checks include raw VBI capture, sliced VBI capture, MPEG VBI insertion/reinsertion, passthrough CC/WSS behavior, and no malformed `bytesused` after conversion.
