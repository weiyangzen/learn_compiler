# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.wrap/func.wrap.func/func.wrap.func.con/alloc_rfunction.verify.cpp

## Purpose
Negative conformance coverage for removed allocator-aware `std::function` constructors after C++14, verifying the declarations are not viable.
Source synopsis/comment signals: `<functional>`; `class function<R(ArgTypes...)>`; `template<class A> function(allocator_arg_t, const A&, function&&);`; `#include <functional>`; `class A`.

## Important APIs/Data Structures
- Standard/library surface: `std::function`, `std::allocator_arg_t`, `std::allocator_arg`, `std::allocator`, `std::move`.
- Local helper types: `A`.
- Local helper functions/templates: `g`, `f`.

## Control Flow
The file is a negative compile/verify test. It defines/uses entry points or helper functions such as `g`, `f`. Expected diagnostics embedded in comments drive the failure path; 1 expected-error/warning/note marker(s) document the required compiler response. Lit annotations gate this flow: `UNSUPPORTED: c++03, c++11, c++14`.

## Dependencies
standard headers `<functional>`, `<memory>`, `<utility>`.

## Integration Points
Integrates with libc++ `<functional>` `std::function` conformance coverage and nearby helper fixtures such as `function_types.h` where included.

## Risks
Diagnostic text and overload-resolution failure modes can be brittle when implementation constraints are refactored. Language-mode gates are part of the contract; running under the wrong dialect can invert the intended pass/fail result.

## Test/Build Signals
lit/clang verify mode checks annotated diagnostics. annotations: `UNSUPPORTED: c++03, c++11, c++14`. 1 expected diagnostic marker(s).
