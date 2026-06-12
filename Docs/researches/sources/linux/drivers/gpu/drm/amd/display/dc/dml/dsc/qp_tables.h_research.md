# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dsc/qp_tables.h

## Purpose
This header contains static DSC rate-control quantization-parameter lookup tables. The tables map bits-per-pixel values to 15-entry QP sets for different color modes, bit depths, and min/max bounds.

## Important APIs/Data Structures
- The file defines many `static const qp_table` objects named `qp_table_<mode>_<bpc>bpc_<min|max>`.
- Modes represented include 444, 422, and 420. Bit depths include 8, 10, and 12 bpc. Each table row has a `float bpp` key and a 15-element QP set.
- The `qp_table` and `qp_set` types are defined by `rc_calc_fpu.h`; this header expects those definitions before inclusion.

## Control Flow
This file has no executable control flow. It is included by `rc_calc_fpu.c`, where `get_qp_set()` selects a table and indexes it based on requested bpp.

## Dependencies
- Depends on `struct qp_entry`, `qp_table`, and `qp_set` from `rc_calc_fpu.h`.
- Included only after those types are available.

## Integration Points
- `rc_calc_fpu.c` references these tables via token-pasted names in `TABLE_CASE()` switch cases.
- The table ordering and bpp increments are part of the contract: `get_qp_set()` computes `index = (bpp - table[0].bpp) * 2`, so rows must be in 0.5 bpp increments starting at the first entry.
- The table values feed DSC `rc_params.qp_min` and `rc_params.qp_max`.

## Risks
- There are no include guards in this file. It is intended for controlled inclusion from one C file after the needed typedefs are defined.
- If a table is not sorted or does not use 0.5 bpp increments, `get_qp_set()` will select the wrong row.
- Missing bpp coverage causes `get_qp_set()` to log an error and leave the caller's QP set unchanged.
- Editing table constants is high risk because they represent codec/hardware tuning values.

## Test/Build Signals
- Compilation of `rc_calc_fpu.c` validates that all token-pasted table names referenced by `TABLE_CASE()` exist.
- DSC tests should verify QP min/max sets for representative RGB/444/422/420, 8/10/12 bpc, and bpp boundary values.
- Golden DSC PPS or rate-control parameter comparisons are the best behavioral signal.
