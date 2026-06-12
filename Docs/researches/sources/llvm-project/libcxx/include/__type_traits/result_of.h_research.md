# Research: sources/llvm-project/libcxx/include/__type_traits/result_of.h

## Purpose
Provides deprecated `std::result_of` support for pre-C++20 compatibility.

## Important APIs/Data Structures
Primary `result_of<Callable>` is declared deprecated in C++17; specialization `result_of<F(Args...)>` derives from `__invoke_result<F, Args...>`; `result_of_t` aliases the nested `type`.

## Control Flow
For function-type syntax, the trait reuses the modern invoke-result implementation, preserving INVOKE rules while exposing the old API.

## Dependencies
Includes `invoke.h` and `__config`.

## Integration Points
Public `<type_traits>` compatibility layer for legacy code still using `result_of`.

## Risks
Deprecated API must remain available in the right language modes without conflicting with `invoke_result`. Diagnostics and removal gates are standard-version sensitive.

## Test/Build Signals
Compile tests should cover member pointers, function objects, references, deprecated warnings, and language-mode availability.
