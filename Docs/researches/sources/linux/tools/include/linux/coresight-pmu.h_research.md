# Research: sources/linux/tools/include/linux/coresight-pmu.h

## Purpose
Defines CoreSight ETM PMU naming and AUX hardware ID field masks for perf tooling.

## Important APIs/data structures
`CORESIGHT_ETM_PMU_NAME`, `CORESIGHT_LEGACY_CPU_TRACE_ID`, `CS_AUX_HW_ID_*_MASK`, and AUX HW ID major/minor version constants.

## Control flow
No runtime flow; macros compute legacy trace IDs and define GENMASK-based fields inside `PERF_RECORD_AUX_OUTPUT_HW_ID` payloads.

## Dependencies
Includes `linux/bits.h` for `GENMASK_ULL`.

## Integration points
Perf/CoreSight tooling can decode CPU trace IDs, sink IDs, and AUX HW ID format versions using these constants.

## Risks
Legacy trace ID calculation is retained for compatibility and may not match dynamic allocation on newer systems unless used in the documented fallback cases.

## Test/build signals
Decode tests should verify field extraction for trace ID, sink ID, and version nibbles.
