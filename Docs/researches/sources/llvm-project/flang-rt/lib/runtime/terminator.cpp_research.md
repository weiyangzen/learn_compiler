# Research: sources/llvm-project/flang-rt/lib/runtime/terminator.cpp

## Purpose

`terminator.cpp` implements fatal runtime diagnostics, crash-handler integration, process exit helpers, and image-termination callback dispatch. It is the common failure and termination backend used by many Flang runtime components.

## Important APIs/Data Structures

- `Terminator::RegisterCrashHandler`, `InvokeCrashHandler`, and `CrashArgs` support host crash customization and formatted diagnostics.
- `CrashHeader`, `CrashFooter`, and `CheckFailed` format fatal runtime errors and abort or trap.
- Static callback pointers track normal-end, fail-image, and error-termination hooks.
- `SetNormalEndCallback`, `SetFailImageCallback`, and `SetErrorCallback` install those hooks.
- `NormalExit`, `ErrorExit`, `SynchronizeImagesOfNormalEnd`, `NotifyOtherImagesOfFailImageStatement`, and `NotifyOtherImagesOfErrorTermination` perform process/image termination steps.

## Control Flow

Fatal diagnostics print a standard header containing optional source file and line, print the formatted message, then run `CrashFooter`. On host builds the footer writes a newline, flushes runtime I/O on crash when enabled, notifies other images of error termination, and aborts. Device builds print with `printf`, notify images, and call `DeviceTrap`.

`CheckFailed` formats failed runtime assertions using either the call-site file/line or the terminator's stored source location.

Normal and error exits first invoke the relevant image callback path, then call `std::exit`. Callback dispatch is conditional on the corresponding static function pointer being non-null.

## Dependencies

- `flang-rt/runtime/terminator.h` declares `Terminator` and termination APIs.
- Host paths use `<cstdio>` and `<cstdlib>`.
- I/O crash flushing is through `io::FlushOutputOnCrash` when not targeting GPU.
- Device paths depend on `DeviceTrap` and runtime offload macros.

## Integration Points

- Runtime code constructs `Terminator` objects with source and line information and calls `Crash` or `RUNTIME_CHECK`.
- STOP and ERROR STOP handling in `stop.cpp` delegates to `NormalExit` and `ErrorExit`.
- Coarray/image runtimes register callbacks so termination can synchronize or notify other images.
- Tests and embedding applications can register a crash handler on host builds to observe formatted fatal errors before abort.

## Risks

- Callback pointers are global and not synchronized; concurrent registration or termination can race.
- `CrashFooter` is non-returning and may abort after invoking callbacks, so callbacks must not depend on normal unwinding.
- Crash-handler support is omitted under `RT_DEVICE_COMPILATION`.
- Fatal diagnostics print to `stderr` or device stdout directly and may interleave under concurrent crashes.

## Test/Build Signals

- Host tests should validate crash message formatting, source location inclusion, and callback invocation in subprocesses.
- Image callback tests should verify normal, error, and fail-image callback paths independently.
- GPU/offload builds should cover `DeviceTrap` paths at compile time.
- I/O crash flushing behavior depends on non-GPU host configuration and should be tested with open output units.
