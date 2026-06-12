# Research: sources/linux/arch/powerpc/perf/power7-events-list.h

## Purpose
This header provides the long-form POWER7 raw event catalog used to build the `events/` sysfs directory for the POWER7 PMU. It is a data-only list of named event encodings expressed through an `EVENT()` macro.

## Important APIs/data structures
- Each line is `EVENT(PM_<name>, <code>)`, for example `PM_INST_CMPL`, `PM_CYC`, `PM_L1_ICACHE_MISS`, `PM_L2_LD`, and a large set of marked, LSU, VSU, nest, cache, branch, and translation events.
- The header does not define the macro itself; includers decide whether each entry becomes a `POWER_EVENT_ATTR`, a pointer in an attribute array, or another generated artifact.

## Control flow
- No runtime control flow exists here. The only “flow” is preprocessor expansion when `power7-pmu.c` includes the file under different `EVENT()` definitions to generate event metadata.

## Dependencies
- Requires an includer-defined `EVENT()` macro.
- Consumed by `power7-pmu.c`.

## Integration points
- Feeds the POWER7 PMU sysfs event namespace, allowing userspace to request named raw events beyond the small generic/cache mapping tables.
- Works together with `power7-pmu.c` generic-event aliases so both standardized and POWER7-specific names are exposed.

## Risks
- Large generated headers are easy to drift from vendor documentation; there is no local validation layer.
- Because the file is reused under multiple macro definitions, syntax changes or missing trailing tokens can break several generated arrays at once.

## Test/build signals
- Build signal is successful preprocessing in `power7-pmu.c` both for attribute definition and pointer-array construction.
- Runtime signal is presence of a large `events/` sysfs catalog for the POWER7 PMU with names matching the entries here.
