# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn42.c

## Purpose
`dml2_pmo_dcn42.c` implements DCN42 PMO p-state policy. It restricts p-state strategies to vblank-only methods for one through four display configurations and initializes expanded strategy lists using the DCN4 FAMS2 expansion helper.

## Important APIs/Data Structures
- Exported APIs are `pmo_dcn42_initialize()` and `pmo_dcn42_test_for_pstate_support()`.
- Static strategy lists define `per_stream_pstate_method` as `dml2_pstate_method_vblank` for active streams and `dml2_pstate_method_na` for unused slots.
- Uses `struct dml2_pmo_instance`, `struct dml2_pmo_pstate_strategy`, PMO DCN4 scratch/init data, and DCN4 helper functions such as `dcn4_get_minimum_reserved_time_us_for_planes()` and `dcn4_get_vactive_pstate_margin()`.

## Control Flow
Initialization stores SOC/IP/options/limits, zeros FAMS-related refresh-rate limits because DCN42 does not use SubVP/DRR FAMS features, selects override or default base strategy lists for display counts 1-4, asserts base-list size, and expands strategies into PMO init data. Testing returns true when all streams are blanked, rejects negative current candidates, then verifies every stream in the selected strategy uses vblank and has enough reserved time with no vactive p-state margin.

## Dependencies
Includes `dml2_pmo_dcn42.h`, `lib_float_math.h`, `dml2_debug.h`, and `dml2_pmo_dcn4_fams2.h`. It depends on DCN4 PMO/FAMS2 data structures and helpers even though DCN42 strategy content is vblank-only.

## Integration Points
The PMO factory should use this initializer/tester for DCN42 p-state policy. DPMM later uses p-state support results when deciding whether to clamp UCLK/FCLK and program watermarks.

## Risks
- Strategy expansion uses DCN4 FAMS2 infrastructure; future FAMS2 changes must preserve vblank-only behavior for DCN42.
- `REQUIRED_RESERVED_TIME` is derived only from DRAM clock change blackout, so FCLK or other latency requirements would need explicit policy updates.
- Override strategy lists can introduce non-vblank methods; the test rejects them, but initialization still expands them.
- The code assumes display count does not exceed `PMO_DCN4_MAX_DISPLAYS`.

## Test/Build Signals
Tests should cover 1-4 stream default strategies, override strategy lists, all-streams-blanked fast path, insufficient reserved vblank time, positive vactive margin rejection, and negative candidate rejection. Build signals include availability of DCN4 FAMS2 helper declarations and PMO DCN42 factory wiring.
