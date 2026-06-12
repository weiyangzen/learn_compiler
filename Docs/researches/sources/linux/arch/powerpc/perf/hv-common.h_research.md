# Research: sources/linux/arch/powerpc/perf/hv-common.h

## Purpose
Declares shared hypervisor-perf capability structures and provides macros for defining perf config bit ranges and matching sysfs format attributes used by hypervisor PMUs.

## Important APIs/data structures
- `struct hv_perf_caps`: compact bitfield representation of hypervisor capability query results.
- `hv_perf_caps_get()`: shared capability-query prototype.
- `EVENT_DEFINE_RANGE_FORMAT()`: emits both a perf sysfs format attribute and accessor helpers for a named bit range.
- `EVENT_DEFINE_RANGE_FORMAT_LITE()`: emits only the format attribute.
- `EVENT_DEFINE_RANGE()`: emits `event_get_<name>()` and `event_get_<name>_max()` helpers.

## Control flow
- Headers that describe perf config layouts use these macros to generate both sysfs-visible format strings and runtime bit-extraction helpers.
- `hv-24x7.c` uses the generated accessors to decode packed `attr.config`, `config1`, and `config2` fields in event validation and request construction.

## Dependencies
- Depends on perf’s `PMU_FORMAT_ATTR` machinery and compile-time `BUILD_BUG_ON` checks.
- Included by `hv-24x7.c` and any other hypervisor PMU code that needs packed config-field helpers.

## Integration points
- Bridges the user-visible sysfs `format` interface and the internal event-field extraction logic for hypervisor PMUs.
- Centralizes the field-definition pattern so packed perf-event encodings stay consistent across declaration and use.

## Risks
- Macro-generated helpers are concise but opaque; incorrect bit ranges would affect both userspace documentation and runtime decoding simultaneously.
- The helper comment notes why the lite variant exists, signaling prior issues with unused generated functions and warning noise.

## Test/build signals
- Header-only macro layer means errors often surface as wrong perf config decoding rather than obvious runtime crashes.
- Compile-time range assertions provide some static safety for bitfield definitions.
