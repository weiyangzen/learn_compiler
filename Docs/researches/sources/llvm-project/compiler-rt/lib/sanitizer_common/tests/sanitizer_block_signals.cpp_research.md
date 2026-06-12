# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_block_signals.cpp

## Purpose
`sanitizer_block_signals.cpp` tests sanitizer signal-blocking helpers on Linux-like platforms.

## Important APIs/Data Structures
It defines a global `received_sig`, `signal_handler()`, and tests `SanitizerCommon.NoBlockSignals`, `SanitizerCommon.BlockSignalsPlain`, and `SanitizerCommon.BlockSignalsExceptPipe`.

## Control Flow
The tests install a signal handler, raise signals with and without sanitizer blocking scopes, verify delivery is delayed or allowed according to the block set, and check that pipe-related exceptions behave as intended.

## Dependencies
It depends on POSIX `signal.h`, `stdio.h`, gtest, and `sanitizer_linux.h` signal blocking utilities.

## Integration Points
Signal blocking is used by sanitizer runtime critical sections that must avoid asynchronous signal reentry while still permitting selected signals.

## Risks
Signal delivery is inherently platform-sensitive and can be affected by process signal masks from the test harness. The tests are not portable to non-POSIX signal models.

## Test/Build Signals
Runtime signal is each signal-blocking gtest observing the expected `received_sig` state before and after leaving the blocking scope.
