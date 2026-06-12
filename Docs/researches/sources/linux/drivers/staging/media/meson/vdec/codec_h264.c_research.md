# Research: sources/linux/drivers/staging/media/meson/vdec/codec_h264.c

## Purpose
This file implements the H.264 codec operations for the Meson VDEC_1 decode path. It loads extended firmware, allocates decoder workspace/reference/SEI buffers, handles firmware mailbox commands for source changes and decoded frames, manages buffer recycling, and provides an EOS sequence for draining.

## Important APIs/Data Structures
- `struct codec_h264` stores extended firmware DMA memory, workspace DMA memory, reference motion-vector memory, SEI DMA memory, macroblock dimensions, and maximum reference count.
- `codec_h264_ops` exports the codec vtable: start/stop, extended firmware load, ISR/threaded ISR, recycle callbacks, EOS sequence, and resume.
- Scratch-register constants define firmware commands, frame status bits, parsed SPS fields, aspect-ratio fields, and SEI-ready flags.
- `eos_sequence` is a synthetic H.264 frame used to trigger firmware drain.
- `par_table` maps H.264 aspect-ratio IDC values to V4L2 pixel-aspect fractions.

## Control Flow
`codec_h264_load_extended_firmware()` allocates codec state and copies the extended firmware payload after the base VDEC_1 microcode. `codec_h264_start()` allocates workspace and SEI buffers, powers VLD bits, writes workspace/firmware/SEI addresses to scratch registers, enables error correction, and sets threshold registers. A source-change mailbox command causes parsed macroblock/crop/reference information to be read, pixel aspect ratio updated, and `amvdec_src_change()` emitted with `max_refs + 5` capture buffers. When userspace resumes capture after the source-change event, `codec_h264_resume()` maps canvases, allocates reference MV memory, and programs reference buffer limits. Frame-ready commands iterate firmware frame-status entries, derive buffer index/field/offset, and complete capture buffers by index. Fatal or unsupported-size commands abort the session. Stop frees all DMA allocations.

## Dependencies
The file uses V4L2 mem2mem helpers, VB2 DMA-contig APIs, register helpers from `vdec_helpers.h`, DOS register definitions from `dos_regs.h`, and the shared `amvdec_session`/`amvdec_codec_ops` contract from `vdec.h` through `codec_h264.h`.

## Integration Points
VDEC_1 firmware loading calls `load_extended_firmware()` for H.264. The core stream lifecycle calls `codec_h264_start()`, and VDEC_1 mailbox IRQs dispatch into the codec ISR pair. Source-change and buffer-completion calls integrate with the generic V4L2 mem2mem session in `vdec.c` and timestamp matching in helpers. Recycling writes decoded buffer indexes back through AV scratch registers when firmware has room.

## Risks
Failure after workspace allocation but before SEI allocation leaks workspace until stop is called only if the caller reaches that cleanup path; this start path returns `-ENOMEM` directly after failed SEI allocation. The EOS sequence is a large hard-coded bitstream with no alternative. Reference MV allocation happens on resume, so allocation failure aborts a running session. Scratch-register protocol is firmware-specific and lightly validated. Aspect-ratio and crop parsing trust firmware-provided fields. Buffer index mapping must match canvas setup or completed frames may target the wrong VB2 buffer.

## Test/Build Signals
Build requires the Meson VDEC aggregate and H.264 codec firmware format. Runtime test signals include H.264 stream start, source-change event with expected dimensions, capture queue reconfiguration, decoded frames with timestamps/fields, successful EOS drain, and absence of fatal-width/height mailbox errors. Recycle behavior can be exercised by streams with enough reference pressure to fill firmware buffer slots.
