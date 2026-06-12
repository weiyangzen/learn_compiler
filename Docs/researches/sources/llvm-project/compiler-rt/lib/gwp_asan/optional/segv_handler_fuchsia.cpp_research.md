# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/optional/segv_handler_fuchsia.cpp

## Purpose
This file provides a Fuchsia stub implementation of the optional GWP-ASan signal handler.

## Important APIs/Data Structures
It implements `installSignalHandlers()` and `uninstallSignalHandlers()` as no-ops.

## Control Flow
All parameters are ignored and no state is installed. No crash-report control flow occurs in this implementation.

## Dependencies
It includes `optional/segv_handler.h` only.

## Integration Points
Fuchsia builds can satisfy the optional handler interface without POSIX signals. The test harness accounts for Fuchsia limitations by not enabling recoverable signal tests.

## Risks
Users expecting in-process signal reports on Fuchsia will not get them from this optional component. Passing null callbacks is harmless only for this stub.

## Test/Build Signals
Fuchsia build/link success is the main signal; behavior is intentionally absent.
