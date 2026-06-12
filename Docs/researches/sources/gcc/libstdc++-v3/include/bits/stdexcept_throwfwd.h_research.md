# Research: sources/gcc/libstdc++-v3/include/bits/stdexcept_throwfwd.h

## Purpose

This header declares the internal throw-helper functions used throughout libstdc++ for `<stdexcept>`-style failures, and it also supplies termination-based fallback implementations for selected helpers in non-hosted builds. It is the default lightweight dependency used by internal headers that need throw entry points without pulling in the full exception-class definitions.

## Important APIs/data structures

- Forward declarations for:
  - `__throw_logic_error`
  - `__throw_domain_error`
  - `__throw_invalid_argument`
  - `__throw_length_error`
  - `__throw_out_of_range`
  - `__throw_out_of_range_fmt`
  - `__throw_runtime_error`
  - `__throw_overflow_error`
  - `__throw_underflow_error`
- In modern constexpr-exception mode these are declared as `constexpr` inline-capable functions.
- In the traditional hosted path they are declared with `__noreturn__`, `__cold__`, and formatting attributes where appropriate.
- In the non-hosted path, a subset is defined inline to call `std::__terminate()`.

## Control flow

The file dispatches entirely on configuration:

1. In hosted builds with modern constexpr-exception support, it provides only constexpr declarations so definitions can be supplied later by `stdexcept_throwdef.h`.
2. In ordinary hosted builds, it provides classic non-returning function declarations that are resolved elsewhere in the library.
3. In non-hosted builds, it inlines fallback definitions for selected helpers that simply terminate, reflecting the absence of full exception support infrastructure.

There is no richer runtime control flow than the termination fallback bodies in the non-hosted branch.

## Dependencies

- `bits/c++config.h` and `bits/exception_defines.h` for hostedness and exception feature macros.
- `std::__terminate()` from the surrounding exception support infrastructure in the non-hosted inline fallback branch.

## Integration points

- This is the common dependency for internal headers that need throw-helper declarations but should avoid depending on the full `<stdexcept>` machinery.
- It is the fallback include used by `bits/stdexcept_throw.h` outside the specialized constexpr-exception definition path.
- Many libstdc++ headers use these helpers to translate error conditions into standard exception behavior or termination in freestanding/non-hosted environments.

## Risks

- The hosted and non-hosted branches intentionally expose different semantics; using the wrong branch for a build mode would be a serious configuration bug.
- The forward declarations must stay synchronized with the definitions in `stdexcept_throwdef.h` and the runtime library symbols, including attributes and variadic formatting signatures.
- Because only some helpers have inline non-hosted fallbacks here, consumers must not assume all stdexcept categories are uniformly available without the hosted runtime.

## Test/build signals

- Build signal: headers that include this file should compile cleanly in hosted, freestanding, exceptions-enabled, and exceptions-disabled configurations.
- Link signal: hosted declarations must resolve to the library-provided definitions without signature mismatches.
- Behavioral signal: non-hosted builds should terminate rather than attempt unavailable exception construction for the helpers defined inline here.
