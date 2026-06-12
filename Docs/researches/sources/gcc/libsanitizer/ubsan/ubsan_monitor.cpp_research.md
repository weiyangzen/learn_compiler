# Research: sources/gcc/libsanitizer/ubsan/ubsan_monitor.cpp

## Purpose
Implements the monitor-facing hook layer that exposes the most recent UBSan report to an external observer process.

## Important APIs/Data Structures
- Key APIs/symbols: `UndefinedBehaviorReport`, `RegisterUndefinedBehaviorReport`, `__ubsan_on_report`, `__ubsan_get_current_report_data`.
- Build/feature gates: `SANITIZER_WEAK_DEFAULT_IMPL`.

## Control Flow
When a new error-level diagnostic is prepared, `UndefinedBehaviorReport` registers itself as the current report, copies the message text, and fires the weak `__ubsan_on_report` callback. External code can then call `__ubsan_get_current_report_data` to retrieve the issue kind, message, source location, and optional memory address.

## Dependencies
Visible source dependencies: `"ubsan_monitor.h"`. Important compile/runtime gates: `SANITIZER_WEAK_DEFAULT_IMPL`.

## Integration Points
This file is driven by `ubsan_diag.cpp` and depends on the diagnostic location/value types. It deliberately keeps the callback weak so platform-specific monitors can opt in without affecting normal builds.

## Risks
The API only exposes data until the next report arrives, so consumers must copy it promptly. There is also some in-place message normalization, which means external tools should not assume the internal diagnostic buffer is immutable.

## Test/Build Signals
Signals are monitor integration tests and successful linkage of the weak callback interface. Normal UBSan builds can ignore it, but the ABI must remain stable for users that rely on report monitoring.
