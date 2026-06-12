# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_utils.c

## Purpose
`dml2_core_utils.c` implements small reusable helpers for DML2 core calculations: format classification, support logging, BPP derivation, rounding, pipe-to-plane mapping, tiling properties, QoS/DPM index lookup, implicit SubVP expansion, encoder/link classification, ODM detection, and frame-time calculation.

## Important APIs/Data Structures
- Format helpers classify 4:2:0, 4:2:2 planar, 4:2:2 packed, and dual-plane source formats.
- `dml2_core_utils_print_mode_support_info()` logs mode-support failure or full status fields from `struct dml2_core_internal_mode_support_info`.
- `dml2_core_utils_get_stream_output_bpp()` derives output BPP per plane from stream timing DSC and output format.
- Mapping helpers include `dml2_core_util_get_num_active_pipes()` and `dml2_core_utils_pipe_plane_mapping()`.
- Tiling helpers expose tile block size, horizontal-contiguous segment behavior, linear swizzle detection, vertical rotation detection, and GFX version selection.
- `dml2_core_utils_expand_implict_subvp()` creates phantom streams and planes from stage3 SVP metadata.
- Encoder helpers classify stream encoder requirements, DSC capability, DIO/HPO DP, DP link-rate encoding, and ODM split modes.

## Control Flow
Most helpers are switch or loop based. The implicit SubVP path copies the base display config, initializes scratch mappings, optionally disables unbounded requesting before stage3 completion, appends phantom streams for valid SVP metadata, appends phantom planes for affected streams, and marks main planes as SVP main pipes.

## Dependencies
The file includes `dml2_core_utils.h`, which brings in DML2 internal shared types, debug logging, and float math helpers. It uses `DML_ASSERT`, `DML_LOG_VERBOSE`, `memcpy`, `memset`, and math helpers such as `math_ceil2`, `math_min2`, and `math_log2_approx`.

## Integration Points
Core calculation code uses these helpers while translating top-level display configs into internal model inputs and support outputs. PMO/DPMM behavior depends on the same display fields, especially SVP, p-state, and encoder classifications.

## Risks
- `dml2_core_utils_div_rem()` dereferences `remainder` and divides by `divisor` without local guards.
- `dml2_core_utils_get_qos_param_index()` contains a duplicated `index = i - 1` statement and assumes table ordering and sentinel zero behavior.
- `dml2_core_utils_expand_implict_subvp()` increments stream/plane counts and assumes sufficient capacity in fixed-size arrays.
- Switch defaults assert on unknown enums; new formats or swizzles require explicit updates.

## Test/Build Signals
Useful tests cover all source formats, swizzle modes, encoder classes, DP rates, zero/edge rounding inputs, SubVP expansion with and without stage3 metadata, and pipe mapping for multi-DPP planes. Build signals include successful linkage for every declaration in `dml2_core_utils.h`.
