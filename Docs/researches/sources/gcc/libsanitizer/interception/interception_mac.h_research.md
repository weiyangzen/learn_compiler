# Research: sources/gcc/libsanitizer/interception/interception_mac.h

## Purpose
This header provides the macOS backend hook for the interception framework, but it intentionally reduces runtime interception registration to a no-op because Darwin interposition is decided at compile/load time.

## Important APIs/data structures
- `INTERCEPT_FUNCTION_MAC(func)` expands to nothing.
- `INTERCEPT_FUNCTION_VER_MAC(func, symver)` also expands to nothing.
- The header enforces inclusion only through `interception.h`.

## Control flow
There is no runtime registration flow. Interceptor installation on macOS is performed by the interpose-section macros in `interception.h`, so calls that would actively register hooks on Linux or Windows become empty on this platform.

## Dependencies
It depends on `SANITIZER_APPLE` platform gating and on macro definitions from `interception.h`.

## Integration points
This file is the formal platform-specific counterpart to `interception_linux.h` and `interception_win.h`, allowing the generic `INTERCEPT_FUNCTION` macro in `interception.h` to dispatch uniformly.

## Risks
The no-op interface can hide the fact that macOS interception semantics are fundamentally different. Code that checks a boolean return from `INTERCEPT_FUNCTION(...)` on other platforms has no equivalent runtime signal here.

## Test/build signals
The header’s existence is mostly a build-structure signal: it keeps platform dispatch explicit and prevents accidental use outside the interception framework.
