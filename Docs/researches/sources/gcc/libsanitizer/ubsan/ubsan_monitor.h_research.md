# Research: sources/gcc/libsanitizer/ubsan/ubsan_monitor.h

## Purpose
Declares the monitor/report-inspection interface for UBSan diagnostics.

## Important APIs/Data Structures
- Key types: `UndefinedBehaviorReport`.
- Key macros/constants: `UBSAN_MONITOR_H`.

## Control Flow
The header defines the `UndefinedBehaviorReport` wrapper and the two exported C hooks used to observe a freshly generated report and query its contents.

## Dependencies
Visible source dependencies: `"ubsan_diag.h"`, `"ubsan_value.h"`. Important compile/runtime gates: `UBSAN_MONITOR_H`, `SANITIZER_INTERFACE_ATTRIBUTE`.

## Integration Points
It ties `ubsan_diag.cpp` to embedders or monitor processes and depends on both diagnostic and value/location types.

## Risks
Because the data lifetime is intentionally short, consumers that treat the pointers as long-lived will break. The header comments document that contract directly.

## Test/Build Signals
The signal is stable compilation of monitor-aware code and correct C symbol export for the observer hooks.
