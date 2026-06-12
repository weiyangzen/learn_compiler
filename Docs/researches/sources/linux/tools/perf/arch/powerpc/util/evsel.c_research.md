# Research: sources/linux/tools/perf/arch/powerpc/util/evsel.c

## Purpose
- Selects the PowerPC sample-weight representation used for perf events.

## Important APIs/Data Structures
- `arch_evsel__set_sample_weight()` is the architecture hook for configuring weight sampling.
- `evsel__set_sample_bit(evsel, WEIGHT_STRUCT)` requests structured weight data.

## Control Flow
- The hook unconditionally sets the `WEIGHT_STRUCT` sample bit.
- No event-type branching is performed locally.

## Dependencies
- Depends on generic perf evsel helpers and sample-bit definitions.
- Relies on kernel PowerPC PMUs providing structured weight data where appropriate.

## Integration Points
- Called by generic event setup when a user requests sample weight on PowerPC.
- Aligns perf user-space expectations with PowerPC weight field layout.

## Risks
- If a PMU only supports legacy weight fields, unconditional structured weight may not be appropriate.
- Behavior depends on generic code calling this hook at the right point in evsel configuration.

## Test/Build Signals
- Build signal is successful PowerPC perf utility compilation.
- Runtime signal is PowerPC samples carrying structured weight fields when requested.
