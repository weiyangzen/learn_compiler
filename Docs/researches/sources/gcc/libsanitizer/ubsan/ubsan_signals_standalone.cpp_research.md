# Research: sources/gcc/libsanitizer/ubsan/ubsan_signals_standalone.cpp

## Purpose
Installs standalone UBSan signal interceptors and deadly-signal handlers so fatal signals can be reported through the sanitizer reporting machinery.

## Important APIs/Data Structures
- Key APIs/symbols: `InitializeDeadlySignals`, `OnStackUnwind`, `UBsanOnDeadlySignal`.
- Key macros/constants: `COMMON_INTERCEPT_FUNCTION`, `SIGNAL_INTERCEPTOR_ENTER`.

## Control Flow
On Android and Fuchsia the function is intentionally a no-op, but on other supported platforms it initializes signal interceptors once, optionally checks whether static linking left `sigaction` interception unavailable, and then installs deadly-signal handlers that unwind and report via the shared signal helpers.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"sanitizer_common/sanitizer_platform.h"`, `"interception/interception.h"`, `"sanitizer_common/sanitizer_stacktrace.h"`, `"ubsan_diag.h"`, `"ubsan_init.h"`, `"sanitizer_common/sanitizer_signal_interceptors.inc"`. Important compile/runtime gates: `CAN_SANITIZE_UB`, `SANITIZER_FUCHSIA`, `SANITIZER_ANDROID`, `SANITIZER_INTERCEPT_SIGNAL_AND_SIGACTION`.

## Integration Points
This file depends on `interception`, shared signal-interceptor includes, `ubsan_diag`, and the main initialization layer. It is only relevant in standalone mode, where no parent sanitizer is expected to own deadly-signal handling.

## Risks
Signal interception is invasive and platform-specific, which is why Android/Fuchsia are special-cased out. Ordering mistakes here can conflict with other runtimes, debuggers, or VM signal handlers.

## Test/Build Signals
Signals are platform-specific standalone builds and fatal-signal tests. The conditional compile and runtime guards are as important as the happy path because they prevent unsupported interception modes from breaking programs.
