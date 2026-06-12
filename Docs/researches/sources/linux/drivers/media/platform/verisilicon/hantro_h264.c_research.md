# Research: sources/linux/drivers/media/platform/verisilicon/hantro_h264.c

## Purpose
`hantro_h264.c` provides common H.264 decoder state preparation for Hantro hardware. It allocates the auxiliary CABAC/POC/scaling-list table, tracks DPB entries across requests, builds hardware reference bitmaps/lists, and exposes helpers used by G1 and other H.264 run functions.

## Important APIs/Data Structures
- `struct hantro_h264_dec_priv_tbl` describes the coherent auxiliary table: CABAC init data, POC entries, and scaling lists.
- Static `h264_cabac_table[]` seeds the CABAC table copied during init.
- `hantro_h264_dec_init()` and `hantro_h264_dec_exit()` allocate/free the coherent auxiliary table.
- `hantro_h264_dec_prepare_run()` fetches controls, updates DPB state, prepares tables, builds P and B reference lists, and handles field-reference deduplication.
- `hantro_h264_get_ref_buf()` returns a reference DMA address with field-selection flags encoded in the low bits.
- `hantro_h264_get_ref_nbr()` returns a DPB frame number or zero for inactive entries.

## Control Flow
Initialization allocates the private table and copies CABAC constants. For each decode job, `hantro_h264_dec_prepare_run()` applies request controls, fetches scaling/decode/SPS/PPS controls, updates the persistent DPB by matching reference timestamps, initializes a V4L2 reference-list builder, stores current POC, fills the POC/scaling auxiliary table, builds P/B lists, and deduplicates field lists when the current picture is a field. G1-specific code then consumes the prepared context to program registers.

## Dependencies
It depends on V4L2 H.264 helper APIs, V4L2 mem2mem timestamps, DMA coherent allocation, `hantro.h`, and `hantro_hw.h`. Hardware-specific run functions depend on its prepared state.

## Integration Points
- `hantro_g1_h264_dec.c` uses prepared control pointers, DPB maps, reflists, auxiliary DMA, and reference helpers.
- Other H.264 hardware variants can reuse the same prepare/init/exit path.
- `hantro_get_ref()` and `hantro_get_dec_buf_addr()` integrate V4L2 capture buffers and postprocessor intermediates.

## Risks
- DPB matching uses `reference_ts`; userspace/kernel timestamp mismatches can cause references to be reassigned and fallback to current output.
- Field-reference deduplication is explicitly trial-and-error based and may trade conformance for behavior on streams with missing fields.
- Scaling-list assembly uses byte-swapped 32-bit copies and only copies the first two 8x8 lists; changes to hardware requirements must revisit packing.
- Low-bit flags are OR-ed into DMA addresses; this assumes buffer alignment leaves those bits available.

## Test/Build Signals
- Build requires V4L2 H.264 stateless helpers and DMA APIs.
- Runtime tests should include H.264 conformance streams with CABAC/CAVLC, scaling matrices, P/B frames, field pictures, MBAFF, long-term refs, and reference timestamp churn.
