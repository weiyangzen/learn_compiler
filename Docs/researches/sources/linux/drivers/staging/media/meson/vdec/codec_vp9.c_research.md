# Research: sources/linux/drivers/staging/media/meson/vdec/codec_vp9.c

## Purpose
This file implements VP9 codec operations for the Meson HEVC/VDEC hardware path. It manages VP9 workspace layout, parser command setup, frame/reference tracking, compressed/linear output programming, loop-filter and probability adaptation logic, source-change handling, drain behavior, and threaded interrupt processing.

## Important APIs/Data Structures
- Extensive register aliases map VP9 firmware scratch registers onto HEVC assist scratch registers.
- Workspace size/offset constants define backing memory regions for IPP, SAO, RPS, PPS, swap buffers, scale LUT, deblock buffers, segment map, probabilities, counts, MMU headers, motion vectors, RPM, and LMEM.
- `union rpm_param` decodes firmware-parsed VP9 frame metadata such as profile, show flags, dimensions, refs, loop filter, bit depth, and segmentation fields.
- `struct codec_vp9` contains the common HEVC buffer state, workspace allocation, parsed RPM, bit-depth/dimensions, reference-frame lists/maps, loop-filter state, and current/previous frame pointers.
- `struct vp9_frame` tracks a destination buffer, reference index, visibility, type, completion state, and dimensions.
- `codec_vp9_ops` exports start/stop, ISR/threaded ISR, pending-buffer count, drain, and resume callbacks.

## Control Flow
Start allocates codec state/workspace, programs workspace register addresses and parser/interrupt controls, loads the shared HEVC parser command stream, initializes VP9 loop-filter registers and reference maps, and attaches private state to the session. On the first parser-done interrupt, the threaded ISR validates status, optionally adapts probability tables, updates prior references, fetches and byte-swaps RPM data, detects bit-depth or resolution changes, and either emits `amvdec_src_change()` or processes the next frame. Frame processing allocates a destination buffer not already used as a reference, syncs reference maps, fills MMU maps when needed, programs motion compensation/references/SAO/decode-head state, initializes loop-filter thresholds, and writes the decode-start status. Completed/showable frames are emitted through helper buffer completion, while retained references stay in the list. Resume after a source change allocates HEVC common buffers, reprograms workspace/decode-head state, restores loop-filter state, and restarts frame processing. Drain flushes pending reference frames, completing visible ones and requeueing hidden ones.

## Dependencies
The file depends on V4L2 mem2mem and VB2 DMA-contig helpers, DOS and HEVC register definitions, shared decoder helpers, and HEVC-common buffer/parser utilities. It relies on platform revision checks, V4L2 pixel formats, mem2mem destination-buffer queues, and the generic timestamp completion logic.

## Integration Points
The VP9 ops table is used by platform format data for VP9 streams. `esparser.c` has a VP9-specific header insertion path before feeding bitstreams. The generic VDEC core uses `num_pending_bufs()` to throttle parser input, `drain()` for shutdown, and `resume()` after source-change events. HEVC-common helpers provide FBC/MMU allocation and reference table programming for VP9.

## Risks
The file encodes a large amount of firmware/hardware protocol state with minimal validation. Frame-reference management includes FIXME warnings for saving refs across resized frames and only logs `show_existing_frame`. Probability adaptation uses many hand-indexed tables and casts workspace bytes to `unsigned int *`, making alignment/endian assumptions important. `codec_vp9_stop()` frees FBC buffers but does not call `codec_hevc_free_mmu_headers()`, so MMU header/map lifetime deserves review. The loop-filter function text contains duplicated conditional text in the visible source, which may be a merge artifact or intentional duplicate only if syntactically balanced. Buffer starvation is managed indirectly by ESParser throttling and pending-frame counts.

## Test/Build Signals
Build requires all HEVC register/helper and VP9 objects in `meson-vdec`. Runtime coverage should include VP9 key/inter frames, hidden frames, show-existing-frame streams, resolution changes, 8-bit and 10-bit content, NV12M output, older and newer platform revisions, EOS/drain, and stress cases with many references to validate throttling and reference-map cleanup.
