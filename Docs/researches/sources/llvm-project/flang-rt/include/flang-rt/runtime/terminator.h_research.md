# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/terminator.h

## Purpose

`terminator.h` declares Flang runtime's image termination and assertion mechanism. It records source locations, formats fatal diagnostics, supports test crash handlers, and exposes normal/error/fail-image termination hooks.

## Important APIs/Data Structures

`Terminator`, `Crash()`, `PrintCrashArgs()`, `CrashHeader()`, `CrashFooter()`, `CrashArgs()`, `CheckFailed()`, `RegisterCrashHandler()`, `RUNTIME_CHECK`, `INTERNAL_CHECK`, exit callback setters, image notification functions, and device `DeviceTrap()` are key APIs.

## Control Flow

Runtime code constructs a `Terminator` with source file/line, calls `Crash()` or `CheckFailed()` on unrecoverable errors, flushes/prints diagnostics, invokes any test hook, and exits or traps depending on host/device compilation.

## Dependencies

It depends on API attributes, stop-code definitions, C varargs/stdio/stdlib, and has an I/O namespace hook `FlushOutputOnCrash()`.

## Integration Points

Nearly every runtime component uses `Terminator` for invariant failures and no-STAT fatal errors. Tests can register crash handlers to assert diagnostics without ending the process.

## Risks

Format-string forwarding is intentionally broad and suppresses compiler warnings. Device builds avoid varargs and have different termination mechanics. Callers must provide accurate source locations for user-facing errors.

## Test/Build Signals

Build signals include host and device compilation. Test signals include captured crash handler messages, check failure predicates, output flushing before crash, normal/error exit callback invocation, and device trap compilation.
