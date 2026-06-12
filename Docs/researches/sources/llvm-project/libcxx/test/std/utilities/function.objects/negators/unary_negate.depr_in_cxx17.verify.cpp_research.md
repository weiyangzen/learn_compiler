# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/negators/unary_negate.depr_in_cxx17.verify.cpp

## Purpose
Verifies C++17 deprecation diagnostics for `unary_negate` from the legacy negator adaptor set.
Source synopsis/comment signals: `<functional>`; `unary_negate`; `#include <functional>`; `typedef int argument_type;`; `bool operator()(argument_type) const { return true; }`.

## Important APIs/Data Structures
- Standard/library surface: `std::unary_negate`.
- Local helper types: `Predicate`.
- Local helper functions/templates: `test`.

## Control Flow
The file is a negative compile/verify test. It defines/uses entry points or helper functions such as `test`. Expected diagnostics embedded in comments drive the failure path; 1 expected-error/warning/note marker(s) document the required compiler response. Lit annotations gate this flow: `UNSUPPORTED: c++03, c++11, c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_NEGATORS`.

## Dependencies
standard headers `<functional>`.

## Integration Points
Integrates with the `<functional>` function-object test suite and checks both classic named functors and transparent C++14-and-later call operators where relevant.

## Risks
Diagnostic text and overload-resolution failure modes can be brittle when implementation constraints are refactored. Language-mode gates are part of the contract; running under the wrong dialect can invert the intended pass/fail result. Deprecated/removed facility tests depend on libc++ opt-in macros and warning policy.

## Test/Build Signals
lit/clang verify mode checks annotated diagnostics. annotations: `UNSUPPORTED: c++03, c++11, c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_NEGATORS`. 1 expected diagnostic marker(s).
