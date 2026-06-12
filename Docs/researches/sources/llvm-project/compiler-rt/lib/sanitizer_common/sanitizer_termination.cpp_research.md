# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_termination.cpp

## Purpose
Implements common sanitizer termination behavior: death callbacks, fatal `Die`, and `CheckFailed` reporting. It centralizes how sanitizer runtimes exit after unrecoverable errors.

## Important APIs and Data Structures
Exports `AddDieCallback`, `RemoveDieCallback`, `SetUserDieCallback`, `Die`, `SetCheckUnwindCallback`, `CheckFailed`, and the C interface `__sanitizer_set_death_callback`. It stores up to five internal callbacks in `InternalDieCallbacks`, one user callback in `UserDieCallback`, and one optional `CheckUnwindCallback`.

## Control Flow
Internal callbacks are added into the first free slot and removed by compacting the array. `Die` runs the user callback first, then internal callbacks in reverse order, then either calls `Abort` or exits with `common_flags()->exitcode`. `CheckFailed` prints the failed condition and thread id, uses an atomic first-thread guard to avoid multiple threads printing competing diagnostics, optionally runs the unwind callback, and then calls `Die`.

## Dependencies
The file depends on `sanitizer_common.h`, `sanitizer_libc.h`, sanitizer flags, atomic operations, thread id helpers, low-level sleep/trap/exit functions, and printing helpers.

## Integration Points
All sanitizer runtime checks and fatal report paths ultimately use `Die` or `CheckFailed`. External users can register a death callback through `__sanitizer_set_death_callback`. Report code in `sanitizer_symbolizer_report.cpp` calls `Die` after fatal signals.

## Risks
Callbacks run during fatal failure and must avoid unsafe dependencies. The internal callback array has a fixed capacity of five. `RemoveDieCallback` assumes callback identity by function pointer. `CheckFailed` may trap quickly on recursion or competing failures, so later diagnostics can be intentionally suppressed.

## Test and Build Signals
Tests should cover death callback ordering, callback removal, `abort_on_error`, exit code behavior, and `CHECK` failure output. Build signal is broad because this file is used by common sanitizer runtimes.
