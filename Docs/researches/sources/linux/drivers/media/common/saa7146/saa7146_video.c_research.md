# Research: sources/linux/drivers/media/common/saa7146/saa7146_video.c

## Purpose
`saa7146_video.c` implements SAA7146 V4L2 video capture operations: supported pixel formats, format validation, standard selection, capture controls, video vb2 queue operations, page-table preparation, streaming start/stop, and video IRQ completion.

## Important APIs/Data Structures
- `formats[]` lists supported packed and planar V4L2 pixel formats, hardware transfer modes, depth, swap flags, and planar flags.
- `saa7146_format_by_fourcc()` maps V4L2 fourcc to `struct saa7146_format`.
- `saa7146_video_ioctl_ops` and `saa7146_vbi_ioctl_ops` expose V4L2 ioctl handlers.
- `video_qops` is the video capture vb2 operation table.
- `saa7146_video_uops` provides init and IRQ completion hooks.
- `saa7146_s_ctrl()` programs brightness, contrast, saturation, hflip, and vflip controls.

## Control Flow
Format negotiation validates the requested fourcc, clamps width/height against the active standard and field mode, computes bytesperline and sizeimage, and rejects changes while the video queue is busy. Standard changes search the extension-provided standards table, reject changes while video or VBI streaming is active, update `vv->standard`, and call an optional standard callback.

Streaming start reserves required resources: packed formats need DMA1/HPS; planar formats also need DMA2/CLP and DMA3/BRS. It clears the RPS0 streaming bit and enables RPS0 interrupts. Buffers allocate one page table for packed formats or three page tables for planar formats, build DMA mappings, and are queued. IRQ completion finishes the current buffer and activates the next. Stop deletes timers, disables capture, returns queued buffers as errors, and frees resources.

## Dependencies
- Includes SAA7146 V4L2/video headers plus V4L2 event/control headers.
- Uses vb2 DMA-SG memory, SAA7146 page-table helpers, common buffer helpers, and capture programming from `saa7146_hlp.c`.
- Depends on extension-provided standards and capabilities.

## Integration Points
- `saa7146_vv_init()` installs these ioctl ops and calls `saa7146_video_uops.init()`.
- `saa7146_register_device()` assigns `video_qops` to video nodes and VBI ioctl ops to VBI nodes.
- RPS0 interrupts from the core finish video buffers through `saa7146_video_uops.irq_done`.

## Risks
- Packed byte-swapped formats are intentionally limited by a hardware bug.
- Planar page-table construction has careful offset math and comments noting user-buffer sensitivity.
- H/V flip controls reject changes only when the video queue is busy.
- Resource use overlaps with VBI for DMA3/BRS when planar capture is active.

## Test/Build Signals
- Build coverage comes through `saa7146_vv.o` and external references to ioctl/qops symbols.
- Runtime validation includes V4L2 format enumeration, format setting, control writes, streaming capture, IRQ completion, and standard changes.
- Tests should include every listed format, packed vs planar capture, field modes, busy-state format/control rejection, and start failure buffer return.
