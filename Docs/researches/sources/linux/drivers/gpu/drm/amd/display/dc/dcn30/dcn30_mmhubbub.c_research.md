# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_mmhubbub.c

## Purpose
This file implements DCN3 MMHUBBUB/MCIF writeback memory programming for warmup, buffer address/size/pitch setup, arbitration, watermark programming, and construction.

## Important APIs/Data Structures
Internal operations are `mmhubbub3_warmup_mcif()`, `mmhubbub3_config_mcif_buf()`, and `mmhubbub3_config_mcif_arb()`. The function table `dcn30_mmhubbub_funcs` also reuses `mmhubbub2_enable_mcif`, `mmhubbub2_disable_mcif`, `mmhubbub2_config_mcif_irq`, and `mcifwb2_dump_frame`. Public construction is `dcn30_mmhubbub_construct()`. Inputs include `struct mcif_warmup_params`, `struct mcif_buf_params`, and `struct mcif_arb_params`.

## Control Flow
Warmup shifts address parameters by 5, programs base and region, enables warmup and software interrupt, waits for completion, acknowledges, and disables warmup. Buffer configuration programs four luma/chroma buffer address pairs including high bits, computes luma/chroma buffer sizes from pitch and destination height, enables address fencing, and writes pitch fields. Arbitration setup writes time per pixel, four urgent watermarks, four pstate watermarks, DRAM speed-change duration, max scaled time, slice size, and arbitration slice size. Construction binds context, instance, function table, and register metadata.

## Dependencies
The file depends on `reg_helper`, `resource.h`, `mcif_wb.h`, `dcn30_mmhubbub.h`, and inherited DCN20 MMHUBBUB/MCIF helpers.

## Integration Points
Writeback buffer manager code calls this through the generic `mcif_wb` function table. It complements DWB CNV/scaler programming by configuring where captured frames are written and how memory arbitration behaves.

## Risks
Address macros mask and shift physical addresses; callers must provide aligned addresses and pitches. Warmup waits with fixed polling parameters. Buffer size is based on destination height and pitch shifted by 8, so bad alignment or height can under-program buffer capacity. Slice size programs `slice_lines - 1`, so zero is invalid.

## Test/Build Signals
Build requires all MCIF/MMHUBBUB fields and inherited helper symbols. Runtime validation should include four-buffer writeback, luma/chroma planar addresses, high-address bits, warmup completion, watermark changes, no overrun interrupts, and frame dump behavior.
