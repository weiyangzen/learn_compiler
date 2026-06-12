# Research: sources/linux/arch/powerpc/perf/req-gen/perf.h

## Purpose
Core req-gen generator for perf-related request interfaces. It turns a declarative request description file into request enums, packed structs, offset assertions, sysfs event attributes, and attribute arrays for hv-gpci style PMU exposure.

## Important APIs/Data Structures
- Required macros: `REQUEST_FILE`, `NAME_LOWER`, `NAME_UPPER`.
- Type-selection helpers `BYTES_TO_BE_TYPE()`, token concatenation helpers, and `REQUEST_VALUE()`.
- Generated artifacts:
  - `enum <name_lower>_requests`
  - `struct <name_lower>_<request>`
  - `<name_lower>_assert_offsets_correct()`
  - `PMU_EVENT_ATTR_STRING(...)` entries for counter/count fields
  - `hv_gpci_event_attrs_v6[]` and `hv_gpci_event_attrs[]`

## Control Flow
- Re-includes `REQUEST_FILE` multiple times under different macro definitions.
- First pass creates request enum values.
- Second pass emits C structs with big-endian field types and byte arrays.
- Third pass emits `BUILD_BUG_ON()` offset checks.
- Fourth and fifth passes build sysfs event attributes and attribute arrays, with special handling for deprecated counter-info-v6 events.

## Dependencies
- Perf sysfs helpers from `<linux/perf_event.h>`.
- `offsetof`, `BUILD_BUG_ON`, `PMU_EVENT_ATTR_STRING`, and req-gen helper headers.
- Request description files must follow the req-gen DSL contract.

## Integration Points
- Used by PowerPC hypervisor PMU code to avoid hand-writing request structs and sysfs metadata.
- Encodes firmware contract details such as request numbers, counter-info versions, field lengths, and offsets.

## Risks
- Heavy macro metaprogramming makes errors difficult to debug.
- Generated layout assumes request descriptions match firmware byte offsets exactly.
- The v6 versus current attribute arrays depend on correct use of the `ENABLE_EVENTS_COUNTERINFO_V6` convention in request files.

## Test/Build Signals
- Strong build-time signals exist: missing required macros trigger `#error`, and `BUILD_BUG_ON` catches field-offset mismatches.
- Runtime signals include expected PMU sysfs event strings and correct firmware request packing.
