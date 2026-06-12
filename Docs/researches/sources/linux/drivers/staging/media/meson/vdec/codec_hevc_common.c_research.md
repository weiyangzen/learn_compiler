# Research: sources/linux/drivers/staging/media/meson/vdec/codec_hevc_common.c

## Purpose
This file provides shared buffer and parser helpers for HEVC-family Meson decode paths, especially VP9 and HEVC code that share the HEVC hardware block. It sets parser microcommands, programs compressed/uncompressed reference buffer tables, allocates/free framebuffer-compression and MMU header buffers, configures decode-head layout, and fills MMU page maps.

## Important APIs/Data Structures
- `vdec_hevc_parser_cmd[]` is the parser command program consumed by HEVC/VP9 setup.
- `codec_hevc_setup_decode_head()` programs decompression/read-mode and AM21C body/header layout registers.
- `codec_hevc_setup_buffers()` allocates optional FBC/downsample buffers and MMU headers, then dispatches GXBB or GXL+ reference table programming.
- `codec_hevc_free_fbc_buffers()` and `codec_hevc_free_mmu_headers()` release per-reference compressed buffers and header/map allocations.
- `codec_hevc_fill_mmu_map()` fills the MMU map with contiguous page numbers for the selected output buffer.

## Control Flow
Callers first decide whether the stream/output path requires FBC/downsample and MMU using inline helpers from the header. `codec_hevc_setup_buffers()` allocates FBC buffers for each queued destination buffer when needed, allocates MMU map/header buffers on G12A-or-newer FBC paths, then writes reference buffer tables differently for GXBB versus GXL+ revisions. Decode-head setup writes two-plane reference mode for non-FBC paths, or compressed body/header lengths and MMU enable bits for FBC paths. MMU map filling is done per decoded frame before hardware is started on that frame.

## Dependencies
The file depends on V4L2 mem2mem destination-buffer iteration, VB2 DMA-contig physical addresses, `amvdec_am21c_*()` size helpers, DOS/HEVC register writes, platform revision constants from `vdec.h`, and inline policy helpers from `codec_hevc_common.h`.

## Integration Points
VP9 uses these helpers directly for workspace/parser setup, output buffer allocation, MMU maps, and decode-head configuration. HEVC codec code outside this work item likely uses the same exports. The helpers integrate capture queue buffer inventory with hardware reference-table registers.

## Risks
Allocation is based on currently queued destination buffers; later buffer changes require careful resume/reconfiguration. `codec_hevc_use_fbc()` and `codec_hevc_use_downsample()` currently reduce policy to `is_10bit`, with TODO comments about 8-bit compressed buffers, so format expansion can alter buffer needs. MMU map filling assumes physically contiguous AM21C-sized pages from either FBC allocations or the first VB2 plane. GXBB and GXL programming paths differ substantially, so revision mistakes can produce silent decode corruption.

## Test/Build Signals
Compile signals include exported symbols resolving for HEVC/VP9 objects. Runtime validation should include 8-bit and 10-bit VP9/HEVC streams, old GXBB and newer GXL/G12/SM1 revisions, NV12M output with downsample/FBC, and source changes that force buffer reallocation and decode-head reprogramming.
