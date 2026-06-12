# Research: sources/gcc/libgo/misc/cgo/test/callback_c.c

## Purpose
This file is the main cgo callback stress fixture. It exercises C-to-Go callbacks, re-entry from C into Go, stack growth around callbacks, string marshaling, background sleeps, and platform-specific time measurement.

## Important APIs/Data Structures
Notable entry points include `callback`, `callGoFoo`, `IntoC`, `mysleep`, `twoSleep`, `callGoStackCheck`, `returnAfterGrow`, `returnAfterGrowFromGo`, and `callGoWithString`. It depends on cgo exports such as `goCallback`, `BackIntoGo`, `BackgroundSleep`, `goStackCheck`, `goReturnVal`, and `goWithString` from `_cgo_export.h`.

## Control Flow
The functions are intentionally small probes. `callback` allocates a large volatile stack buffer before calling back into Go, `IntoC` immediately re-enters Go through `BackIntoGo`, the sleep helpers combine Go and C sleeping paths, and the return-value probes force Go stack growth before returning fixed sentinel values to verify call-frame integrity.

## Dependencies
It depends on `_cgo_export.h`, standard POSIX or Windows timing/sleep APIs, and cgo-generated Go exports with exact names. The Windows and non-Windows branches differ only in how elapsed time is measured and slept.

## Integration Points
This fixture is compiled into the cgo callback test suite. Each tiny function is called from Go code designed to verify specific ABI, scheduler, stack-splitting, or callback semantics across the language boundary.

## Risks
The test intentionally stresses edge behavior, so it is sensitive to calling convention changes, stack-split placement, and callback runtime initialization. The large volatile stack buffer is deliberate but makes this file architecture- and sanitizer-sensitive.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
