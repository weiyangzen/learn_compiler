# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan.h

## Purpose
Declares RTSan's C ABI runtime interface used by compiler instrumentation, interceptors, preinit code, and tests.

## Important APIs/Data Structures
Declares `__rtsan_init`, `__rtsan_ensure_initialized`, `__rtsan_is_initialized`, `__rtsan_realtime_enter`, `__rtsan_realtime_exit`, `__rtsan_disable`, `__rtsan_enable`, `__rtsan_notify_intercepted_call`, and `__rtsan_notify_blocking_call`, all with sanitizer interface visibility where appropriate.

## Control Flow
The header describes call responsibilities but has no executable flow. Instrumented code enters/exits realtime regions, user-facing disable/enable brackets bypass checking, and interceptors notify runtime checks.

## Dependencies
Depends on `sanitizer_common/sanitizer_internal_defs.h` for `SANITIZER_INTERFACE_ATTRIBUTE` and basic sanitizer ABI annotations.

## Integration Points
Included by `rtsan.cpp`, `rtsan_preinit.cpp`, tests, assertion utilities, and interceptor implementations. It is the ABI boundary exposed to compiler-generated `-fsanitize=realtime` calls.

## Risks
ABI changes here require coordinated compiler and runtime changes. The API is depth-based in the implementation, so unbalanced enter/exit or disable/enable calls can corrupt thread-local state.

## Test/Build Signals
Any instrumented RTSan test binary validates that compiler-emitted symbols link. Context and functional tests validate behavior behind these declarations.

