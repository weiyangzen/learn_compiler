# Research: sources/llvm-project/compiler-rt/lib/xray/xray_always_instrument.txt

## Purpose

`xray_always_instrument.txt` is a sanitizer special-case list that forces selected XRay runtime functions to remain instrumented despite runtime-wide avoidance rules.

## Important APIs and Data Structures

It contains `fun:` entries, notably for `__xray::basicLoggingHandleArg0Empty(int, XRayEntryType)` and `__xray::basicLogDynamicInitializer()`.

## Control Flow

Compiler/build tooling reads the list as an always-instrument policy and applies it when compiling XRay runtime sources.

## Dependencies

It depends on special-case-list syntax and exact mangled/demangled function pattern matching supported by the compiler build.

## Integration Points

The file complements `XRAY_NEVER_INSTRUMENT` annotations and build flags so specific runtime functions can participate in instrumentation where needed.

## Risks

Function name drift or signature changes can make entries ineffective. Over-instrumenting runtime code can create recursion, while under-instrumenting can miss initialization behavior intended for tests or runtime hooks.

## Test and Build Signals

Build signals are the special-case list being accepted by the compiler. Runtime/test signals are the listed functions receiving the intended instrumentation behavior.
