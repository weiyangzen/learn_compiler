# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-cabac.h

## Purpose

This header exposes the Rockchip decoder CABAC tables to codec backends. It centralizes the HEVC table size and declares the H.264 and HEVC table symbols defined in `rkvdec-cabac.c`.

## Important APIs/Data Structures

- `RKV_HEVC_CABAC_TABLE_SIZE` defines the flat HEVC CABAC table length as `27456` bytes.
- `extern const s8 rkvdec_h264_cabac_table[4][464][2]` declares H.264 CABAC initialization `(m, n)` pairs for four initialization modes.
- `extern const u8 rkvdec_hevc_cabac_table[RKV_HEVC_CABAC_TABLE_SIZE]` declares the HEVC hardware-ready CABAC data blob.

## Control Flow

This file has no control flow. It participates in compile-time type checking and symbol visibility. Including backends use the declarations to size `memcpy()` calls and to ensure the global CABAC tables match private-table member layouts.

## Dependencies

- Includes `<linux/types.h>` for `s8` and `u8`.
- Consumers in this group are `rkvdec-h264.c` and `rkvdec-hevc.c`; the data definitions are in `rkvdec-cabac.c`.

## Integration Points

- The H.264 backend includes this header before copying the global H.264 table into `struct rkvdec_h264_priv_tbl`.
- The HEVC backend includes this header before copying the global HEVC table into `struct rkvdec_hevc_priv_tbl`.
- The size constant must stay consistent with the HEVC array definition and with the private table's `cabac_table` member.

## Risks

- Changing dimensions here without matching `rkvdec-cabac.c` and backend private-table definitions would either break compilation or silently change DMA table layout assumptions.
- The HEVC size constant is a hardware contract; reducing or expanding it without matching the binary table format can misalign following private-table fields.
- Because these symbols are `extern const`, consumers assume they are immutable and globally shared.

## Test/Build Signals

- Build signal: mismatched declarations and definitions should fail at compile or link time.
- Static review signal: `sizeof(rkvdec_h264_cabac_table)` and `sizeof(rkvdec_hevc_cabac_table)` are used by backend copies, so compile-time dimensions are the primary guard.
- Runtime signal: both H.264 and HEVC context startup should successfully copy the tables into coherent memory and decode CABAC-coded content.
