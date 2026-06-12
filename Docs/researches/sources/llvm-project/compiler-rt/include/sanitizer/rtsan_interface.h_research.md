# Research: sources/llvm-project/compiler-rt/include/sanitizer/rtsan_interface.h

## Purpose

`rtsan_interface.h` defines the public RealtimeSanitizer control surface for temporarily disabling and re-enabling RTSan error reporting.

## Important APIs/Data Structures

The C ABI consists of `__rtsan_disable()` and `__rtsan_enable()`. In C++, the header also defines `__rtsan::ScopedDisabler`, an RAII wrapper that calls those functions only when `__has_feature(realtime_sanitizer)` is active; otherwise it is a no-op type.

## Control Flow

Manual users call `__rtsan_disable()` before a region where RTSan diagnostics should be suppressed, then call `__rtsan_enable()` afterward. C++ users can instantiate `ScopedDisabler` to pair the calls through construction/destruction, with copy and move operations disabled.

## Dependencies

The header depends on `sanitizer/common_interface_defs.h` for `SANITIZER_CDECL` and uses compiler feature detection for `realtime_sanitizer`.

## Integration Points

Instrumented code and runtime-sensitive libraries include this header when they need local suppression of realtime-safety reports. The RAII wrapper integrates with C++ scopes while preserving a C ABI for lower-level users.

## Risks

The disable and enable calls must be paired; mismatches can suppress reports beyond the intended region or re-enable too early. In builds without the realtime sanitizer feature, `ScopedDisabler` intentionally compiles but does nothing, which can hide missing runtime coverage in tests.

## Test/Build Signals

Build with and without `-fsanitize=realtime` should compile the same C++ source. Runtime signals include suppressed diagnostics inside a disabled region, diagnostics resuming after enable/destruction, and no copy or move construction of `ScopedDisabler`.
