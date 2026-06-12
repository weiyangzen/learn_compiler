# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-cabac.c

## Purpose

This file provides the static CABAC initialization tables consumed by the Rockchip stateless video decoder backends. It contains no runtime logic beyond data definitions: the H.264 backend copies `rkvdec_h264_cabac_table` into its coherent private table, while the HEVC backend copies `rkvdec_hevc_cabac_table` into its own private table.

## Important APIs/Data Structures

- `CABAC_ENTRY()` is a local initializer macro for H.264 CABAC context entries. It writes the same context index across four initialization classes: `cabac_init_idc` 0, 1, 2, and intra.
- `const s8 rkvdec_h264_cabac_table[4][464][2]` stores H.264 CABAC `(m, n)` pairs for 464 contexts and four initialization modes.
- `const u8 rkvdec_hevc_cabac_table[RKV_HEVC_CABAC_TABLE_SIZE]` stores the HEVC hardware-ready CABAC table as a flat byte array.
- The H.264 table is built from the H.264 specification's context-variable initialization tables; the HEVC table is already encoded in the byte layout expected by the Rockchip block.

## Control Flow

There is no executable control flow in this file. At compile time, the macro-expanded H.264 initializer and flat HEVC initializer become read-only data. At codec start, `rkvdec-h264.c` and `rkvdec-hevc.c` copy the relevant table into DMA-coherent per-context memory. During a decode run, each backend programs the hardware `cabactbl_base` register to point at that copied table.

## Dependencies

- Includes `rkvdec-cabac.h` for table declarations and `RKV_HEVC_CABAC_TABLE_SIZE`.
- Depends on Linux integer typedefs indirectly through the header (`s8`, `u8`).
- The table layouts are coupled to the private-table structs in `rkvdec-h264.c` and `rkvdec-hevc.c`, which place CABAC data first in the coherent auxiliary allocation.

## Integration Points

- `rkvdec_h264_start()` copies `rkvdec_h264_cabac_table` into `struct rkvdec_h264_priv_tbl::cabac_table`.
- `rkvdec_hevc_start()` copies `rkvdec_hevc_cabac_table` into `struct rkvdec_hevc_priv_tbl::cabac_table`.
- `config_registers()` in each codec backend derives `cabactbl_base` from the private table's DMA address plus the `cabac_table` offset.

## Risks

- The data is opaque to normal unit testing; a single bad literal or array dimension mismatch can create decode corruption rather than an obvious compile failure.
- H.264 entries rely on macro index placement. Duplicate or missing context indices would still compile if the resulting designated initializer is accepted.
- HEVC uses a large flat table, so layout mistakes are hard to review manually and must be validated against hardware behavior or a trusted generator/source.
- The backend copies table data once at start; changes to the global table after allocation are not reflected in already-started contexts.

## Test/Build Signals

- Build signal: successful compilation verifies the declared dimensions and initializer ranges, including the HEVC size constant.
- Runtime signal: H.264 and HEVC decode startup should complete without DMA allocation or register-programming failures, and decoded output should not show entropy-decoder corruption.
- Regression signal: streams using CABAC-heavy coding modes are the meaningful exercise path; CAVLC-only H.264 content would not fully validate the H.264 table.
