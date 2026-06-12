# Research: sources/linux/include/linux/ubsan.h

## Purpose
This header declares or stubs UBSAN failure reporting for undefined-behavior sanitizer trap paths.

## Important APIs/data structures
- `report_ubsan_failure(u32 check_type)` returns a textual report string for a UBSAN check type when trap-oriented UBSAN configurations are enabled.
- When the relevant UBSAN configs are disabled, an inline stub returns `NULL`.

## Control flow
Sanitizer trap handling code calls `report_ubsan_failure()` with a check type and receives either a report string or `NULL` depending on configuration and support.

## Dependencies
The header depends on `CONFIG_UBSAN_TRAP` or `CONFIG_UBSAN_KVM_EL2` for the real declaration and on `u32` being available from prior type includes.

## Integration points
It integrates UBSAN runtime reporting, trap handlers, and KVM EL2 sanitizer handling.

## Risks
Callers must tolerate `NULL` in stub or unknown-check cases. Reporting paths may execute in exception-like contexts and should avoid unsafe operations.

## Test/build signals
Signals include builds with UBSAN trap and KVM EL2 UBSAN options enabled/disabled, and runtime sanitizer failures producing expected report strings.
