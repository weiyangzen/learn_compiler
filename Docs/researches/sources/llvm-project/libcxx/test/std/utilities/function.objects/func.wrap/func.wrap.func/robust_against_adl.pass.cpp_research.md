# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.wrap/func.wrap.func/robust_against_adl.pass.cpp

## Purpose
Checks `std::function` operations do not accidentally trigger argument-dependent lookup on incomplete associated types.
Source synopsis/comment signals: `function is defined for bad_function_call's vtable, its typeinfo and vtable`; `<functional>`; `#include <functional>`; `template<class T> struct Holder { T t; };`; `typedef Holder<Incomplete> *Ptr;`.

## Important APIs/Data Structures
- Standard/library surface: `std::function`, `std::bad_function_call`.
- Local helper types: `Incomplete`, `T`, `Holder`, `Callable`.
- Local helper functions/templates: `no_args`, `one_arg`, `two_args`, `three_args`, `four_args`, `one_arg_void`, `main`.

## Control Flow
The file is a runtime conformance test. It defines/uses entry points or helper functions such as `no_args`, `one_arg`, `two_args`, `three_args`, `four_args`, `one_arg_void`, `main`. Lit annotations gate this flow: `UNSUPPORTED: c++03, asan`.

## Dependencies
standard headers `<functional>`; libc++ test support headers `test_macros.h`.

## Integration Points
Integrates with libc++ `<functional>` `std::function` conformance coverage and nearby helper fixtures such as `function_types.h` where included.

## Risks
Language-mode gates are part of the contract; running under the wrong dialect can invert the intended pass/fail result. Incomplete-type scenarios risk accidental instantiation, ADL, or trait evaluation too early.

## Test/Build Signals
lit treats this as a compile-and-run pass test. annotations: `UNSUPPORTED: c++03, asan`.
