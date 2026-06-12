# Research: sources/linux/drivers/media/common/saa7146/saa7146_hlp.c

## Purpose
This file contains low-level SAA7146 video helper logic for HPS scaling, output format programming, DMA register programming, and RPS capture engine setup.

## Important APIs/Data Structures
- `saa7146_set_hps_source_and_sync()` selects HPS input source and sync port.
- `saa7146_write_out_dma()` writes one of the three video DMA register sets.
- `saa7146_set_capture()` programs window/scaling, output format, clipping, DMA page tables, and RPS0 capture code.
- Horizontal and vertical coefficient tables drive scaling register calculation.
- `struct saa7146_video_dma` carries base/protection/pitch/page/line-byte values for DMA engines.

## Control Flow
Capture setup computes vertical and horizontal scaling from the active standard, requested dimensions, field mode, and flip state. It writes HPS scale/gain/control registers, output format, and disables clipping. Packed formats program DMA1 only; planar formats program DMA1/2/3 with plane-specific page tables and byte-swap ordering. `program_capture_engine()` writes an RPS0 program that waits for field transitions, enables DMA engines, waits for the desired field cadence, disables DMA, raises an interrupt, and stops. `saa7146_set_capture()` points RPS0 at the generated program and starts it.

## Dependencies
- Requires `struct saa7146_vv`, current V4L2 pixel format, active standard geometry, flip flags, and buffer page tables.
- Uses SAA7146 register macros, RPS write macros, and `saa7146_format_by_fourcc()`.
- Called by video buffer activation in `saa7146_video.c`.

## Integration Points
This is the hardware programming backend for video streaming. Higher-level V4L2/vb2 code prepares buffers and formats, then this file translates that state into SAA7146 registers and RPS microcode.

## Risks
- Scaling calculations have hardware-specific limits; vertical zooming is rejected, and horizontal prescale is clamped.
- Several comments note FIXME areas around alternate fields, vflip stop handling, bytesperline for planar formats, and user-buffer offsets.
- Incorrect plane offset/page-table setup can corrupt captured frames or DMA outside expected payload.
- RPS program generation uses implicit `count` state through macros.

## Test/Build Signals
- Build signal: depends on VV header macros and format definitions.
- Runtime signal: capture should produce correctly scaled frames for supported packed and planar formats.
- Debug signal: field mode and size debug logs can validate DMA programming choices.
