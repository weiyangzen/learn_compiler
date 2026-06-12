# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_h265.c

## Purpose
This file implements Cedrus HEVC/H.265 stateless decode support, including SPS/PPS/slice register programming, DPB SRAM layout, tile and entry-point handling, weighted prediction tables, 10-bit side data handling, and codec callbacks.

## Important APIs/Data Structures
The exported `cedrus_dec_ops_h265` supplies full codec operations plus `extra_cap_size`. Local structures include packed `struct cedrus_h265_sram_frame_info` and `struct cedrus_h265_sram_pred_weight`. Constants define neighbor-info, entry-point, and MV-column buffer sizes.

## Control Flow
`cedrus_h265_start()` allocates neighbor-info and coherent entry-point buffers. `cedrus_h265_setup()` validates entry-point count, allocates per-capture MV-column storage, enables the engine, programs bitstream DMA and CTB coordinates, handles tiles/WPP, initializes bitstream parsing, skips to slice data, writes SPS/PPS/slice registers, writes scaling lists and DPB frame info to SRAM, writes reference lists and weighted prediction tables, handles 10-bit output offsets, and enables interrupts. Trigger starts slice decode; stop frees side buffers.

## Dependencies
It depends on V4L2 HEVC stateless controls, vb2 DMA-contig buffers, Cedrus register helpers, and codec bit-depth state from `cedrus.c`.

## Integration Points
`cedrus_video.c` selects this ops table for `V4L2_PIX_FMT_HEVC_SLICE`; `cedrus_dec.c` fills `run->h265` controls and entry-point counts. `cedrus_video.c` calls `extra_cap_size` when capture buffers need extra 2-bit storage for bit depth above 8.

## Risks
Entry-point offsets must exactly match the slice control count or setup returns `-ERANGE`. The code does not support `data_byte_offset == 0`. Tile/WPP logic relies on PPS tile dimensions and entry-point buffer sizing. H.265 IRQ status treats missing success as error after masking status bits.

## Test/Build Signals
Build requires HEVC stateless control APIs. Runtime validation includes HEVC slice decode completing without watchdog timeout, 10-bit streams only on capable variants, correct capture size increase for >8-bit, and successful tiled/WPP streams.
