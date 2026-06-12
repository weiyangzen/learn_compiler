# Research: sources/llvm-project/compiler-rt/lib/interception/interception_mac.h

## Purpose

`interception_mac.h` provides macOS-specific macro definitions for generic interceptor setup. Since macOS interposition is emitted at compile time, the runtime intercept macros are no-ops.

## Important APIs and Data Structures

The file defines `INTERCEPT_FUNCTION_MAC(func)` and `INTERCEPT_FUNCTION_VER_MAC(func, symver)` as empty macros inside `SANITIZER_APPLE`.

## Control Flow

The header may only be included from `interception.h`. When Apple is selected, generic `INTERCEPT_FUNCTION` calls expand to no-ops because the `INTERCEPTOR` macro has already emitted the required `__DATA,__interpose` records.

## Dependencies

It depends on `SANITIZER_APPLE`, `INCLUDED_FROM_INTERCEPTION_LIB`, and the broader macOS macro definitions in `interception.h`.

## Integration Points

`interception.h` includes this file on Apple targets and maps generic interception macros to these definitions. Sanitizer source can call `INTERCEPT_FUNCTION` uniformly across platforms.

## Risks

Because runtime calls are no-ops, missing interposer emission in an interceptor definition cannot be repaired later. Include discipline matters because the header assumes macro context from `interception.h`.

## Test/Build Signals

Signals include successful Apple builds and working sanitizer interposition when libraries are loaded through the expected `DYLD_INSERT_LIBRARIES`/interpose mechanism.
