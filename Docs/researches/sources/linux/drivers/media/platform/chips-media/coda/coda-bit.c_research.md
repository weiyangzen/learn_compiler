# Research: sources/linux/drivers/media/platform/chips-media/coda/coda-bit.c

## Purpose

`coda-bit.c` implements the BIT-processor path for the Chips&Media CODA VPU driver. It owns command submission to the firmware-backed codec engine, hardware reset/recovery, bitstream FIFO management for decoders, per-context auxiliary/framebuffer allocation, encoder and decoder sequence setup, per-picture run preparation/finish handling, and the BIT IRQ completion path. It supplies the `coda_bit_encode_ops` and `coda_bit_decode_ops` context operation tables consumed by the common V4L2 mem2mem driver in `coda-common.c`.

## Important APIs/Data Structures

- `coda_command_async()` and `coda_command_sync()` are the central firmware command dispatch helpers. They restore context registers, set run index/codec mode, trace the command, and write `CODA_REG_BIT_RUN_COMMAND`; the sync form waits for `CODA_REG_BIT_BUSY` to clear.
- `coda_hw_reset()` coordinates optional reset-controller recovery, including CODA960 GDI bus quiescing, restarts the BIT code, and restores the run index.
- `ctx->bitstream_fifo` plus `ctx->bitstream` form a DMA-backed decoder ringbuffer. `coda_kfifo_sync_from_device()`, `coda_kfifo_sync_to_device_full()`, and `coda_kfifo_sync_to_device_write()` translate between `kfifo` indices and CODA read/write pointer registers.
- `struct coda_buffer_meta` records source buffer sequence, timecode, timestamp, FIFO start/end offsets, and last-buffer state so decode output can be matched back to compressed input.
- `ctx->parabuf`, `ctx->psbuf`, `ctx->slicebuf`, `ctx->workbuf`, `ctx->internal_frames[]`, and `ctx->iram_info` are allocated and programmed here for firmware parameter memory, H.264 parameter/slice storage, frame buffers, motion vectors, and optional IRAM scratch regions.
- Exported operation tables:
  - `coda_bit_encode_ops`: queue init, request-buffer allocation, sequence start, picture prepare/finish, sequence end, and release.
  - `coda_bit_decode_ops`: decoder queue init, bitstream/context allocation, sequence init work, decode prepare/finish, timeout handling, sequence end, and release.
- `coda_irq_handler()` acknowledges the BIT interrupt, fetches the active mem2mem context, emits trace completion, and completes `ctx->completion`.

## Control Flow

Encoder flow starts when output buffers are requested: `coda_encoder_reqbufs()` allocates context buffers. `coda_start_encoding()` validates firmware initialization, programs stream buffers, frame memory layout, source size/rate, codec-specific sequence registers, rate-control and slice options, IRAM, internal frame buffers, and then issues `CODA_COMMAND_SEQ_INIT` and `CODA_COMMAND_SET_FRAME_BUF`. It also extracts stream headers with `coda_encode_header()` for H.264 and MPEG-4, using `coda_h264_sps_fixup()` when non-CODA960 H.264 cropping needs manual SPS edits.

Each encode job runs through `coda_prepare_encode()`: pending runtime parameter changes are submitted, source/capture sequences and keyframe/P-frame flags are chosen, saved headers are copied before first/forced H.264 frames, source and output bitstream addresses are written, optional rotation and QP values are programmed, and `CODA_COMMAND_PIC_RUN` is launched. `coda_finish_encode()` reads the write pointer and picture type, calculates payload bytes, copies metadata, completes source and destination buffers, updates GOP state, and keeps EOS flags synchronized.

Decoder setup begins with `coda_decoder_reqbufs()`, which allocates context buffers and a power-of-two DMA write-combined bitstream ringbuffer. Input buffers are copied into this ring by `coda_fill_bitstream()`, which validates JPEG markers, drops empty buffers, optionally repeats small sequence headers, pads H.264/JPEG cases, and appends `coda_buffer_meta` entries. `__coda_decoder_seq_init()` syncs FIFO pointers into hardware, configures reorder/no-interrupt options, codec auxiliary mode, H.264 parameter buffers, and issues sequence init. It then parses stream size, crop and profile/level reports, establishes `ctx->num_internal_frames`, and updates V4L2 controls.

`__coda_start_decoding()` registers internal frame buffers and IRAM addresses through `CODA_COMMAND_SET_FRAME_BUF`. `coda_prepare_decode()` refills the ringbuffer, rejects runs with too little data unless stream end is set, performs lazy sequence setup, configures GDI/VDOA or rotator output, pads trailing JPEG FIFO data, clears success/error registers, syncs FIFO pointers, and starts `PIC_RUN`. `coda_finish_decode()` updates the FIFO read pointer, handles stream-end overshoot, decodes success/error/crop/prescan status, waits for VDOA if active, manages frame-display flags, maps decoded/display frame indices to metadata, returns ready capture buffers, and triggers another bitstream refill if needed.

Sequence teardown is handled by `coda_seq_end_work()`, which sends `CODA_COMMAND_SEQ_END`, may reset CODA960 after decode/encode interaction, reinitializes the FIFO, frees framebuffers, and clears initialized state. Timeouts either reset and mark hold state or synthesize a terminal error buffer for decoder EOS cases.

## Dependencies

This file depends heavily on kernel V4L2 mem2mem and videobuf2 APIs, DMA-contiguous and vmalloc buffer helpers, `kfifo`, clocks/reset, ratelimiting, and CODA register definitions from `coda_regs.h` via `coda.h`. It calls codec helpers from the listed companion files: H.264 padding/profile/SPS fixups, JPEG buffer/header/table helpers, and MPEG-2/MPEG-4 header parsers. It optionally integrates with VDOA through `imx-vdoa.h` when tiled decode output is copied to raster-scan memory. Tracepoints are defined here by including `trace.h` with `CREATE_TRACE_POINTS`.

## Integration Points

`coda-common.c` invokes the exported context ops from the mem2mem scheduler and queue lifecycle. `coda-common.c` also calls `coda_fill_bitstream()`, `coda_bit_stream_end_flag()`, `coda_bitstream_flush()`, `coda_hw_reset()`, and `coda_check_firmware()` for queue, EOS, recovery, and firmware validation paths. `coda-gdi.c` is called through `coda_set_gdi_regs()` before CODA960 BIT runs. The decode path updates profile/level V4L2 controls through `coda_update_profile_level_ctrls()`.

## Risks

- FIFO pointer synchronization is subtle: stale read/write pointers, wraparound, or missing stream-end handling can deadlock the scheduler or corrupt compressed input.
- Metadata/list management must remain paired with FIFO consumption; underflow produces timestamp/sequence mismatches and wrong EOS propagation.
- Several hardware workarounds are product-specific, especially CODA960 reset/GDI/BWB behavior and CODA7/CODA7541 IRAM disabling. Refactoring without preserving product checks risks regressions on older SoCs.
- Sequence initialization tolerates `-EAGAIN` for insufficient data; changing this behavior can break streaming startup for small headers.
- VDOA and tiled-map buffer counts are coupled; too few internal frames cause visible corruption and display-order errors.
- H.264 SPS fixup rejects high-profile/VUI cases and assumes enough header space; callers must continue to handle failures.

## Test/Build Signals

Useful build signals are successful compilation of the CODA media driver with V4L2 mem2mem, videobuf2 DMA-contig/vmalloc, reset, and optional VDOA support. Runtime signals include successful firmware version reporting through `coda_check_firmware()`, video-node registration, no `PIC_RUN timeout` messages, valid EOS events on encoder/decoder stop commands, stable encode/decode of H.264/MPEG-4/MPEG-2/JPEG streams, correct timestamp propagation through reorder cases, and no macroblock error accumulation beyond expected malformed-stream cases.
