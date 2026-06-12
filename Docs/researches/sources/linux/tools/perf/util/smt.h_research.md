# Research: sources/linux/tools/perf/util/smt.h

## Purpose

This header declares the perf utility helpers for detecting SMT state and determining whether a recording covers complete CPU cores.

## Important APIs/Data Structures

- `bool smt_on(void)` reports whether SMT/hyperthreading is enabled.
- `bool core_wide(bool system_wide, const char *user_requested_cpu_list)` reports whether recording scope is system-wide and includes all SMT siblings for each selected core.
- No custom data structures are defined in this header.

## Control Flow

Callers include the header and invoke `smt_on()` for a global SMT-enabled decision or `core_wide()` when they need to validate recording scope against a CPU list. The implementation details live in `smt.c`.

## Dependencies

The declarations require `bool` to be visible to consumers, typically through included perf/Linux headers or prior inclusion of `<stdbool.h>`. The implementation depends on sysfs and CPU topology helpers.

## Integration Points

Perf features that need core-wide collection use these declarations to avoid depending directly on sysfs paths or CPU topology internals. The header is the stable boundary between feature logic and topology detection.

## Risks

- Consumers must include boolean definitions before or through this header in build contexts where `bool` is not already available.
- The header does not document ownership or format expectations for `user_requested_cpu_list`; callers must follow the implementation/topology API conventions.
- Because the implementation caches SMT state, callers should not use `smt_on()` when they require live re-evaluation after topology changes.

## Test/Build Signals

- Compile tests should ensure consumers can include this header in the expected perf build environment.
- Functional signals come from `smt.c` tests for SMT detection and core-wide validation.
