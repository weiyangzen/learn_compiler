# Research: sources/llvm-project/libcxx/test/libcxx/depr/depr.function.objects/adaptors.depr_in_cxx11.verify.cpp

## Purpose
Covers deprecated function object adaptors, including compatibility use in pass tests and diagnostic use in verify tests.

## Important APIs/Data Structures
Important APIs/data structures include `std::const_mem_fun1_ref_t`, `std::const_mem_fun1_t`, `std::const_mem_fun_ref_t`, `std::const_mem_fun_t`, `std::mem_fun`, `std::mem_fun1_ref_t`, `std::mem_fun1_t`, `std::mem_fun_ref`, `std::mem_fun_ref_t`, `std::mem_fun_t`, `std::pointer_to_binary_function`, `std::pointer_to_unary_function`, and others. Expected diagnostics, when present, are part of the public libc++ compatibility contract tested here.

## Control Flow
Control flow is compile-time diagnostic driven: the file intentionally names deprecated or disabled APIs and relies on `expected-warning`/`expected-error` comments to match clang output.

## Dependencies
Depends on `<functional>`, `<cassert>` and libc++ test macros when dialect gates or warning controls are needed.

## Integration Points
These files integrate with libc++ deprecation and ABI-compatibility coverage. They protect both the presence of compatibility shims and the diagnostics users see as standards modes advance.

## Risks
The tests are sensitive to dialect flags, `_LIBCPP_ENABLE_CXX17_REMOVED_*` feature toggles, warning category wording, and whether a name is absent, deprecated, or intentionally resurrected by libc++ compatibility macros. Expected diagnostics include: `'pointer_to_unary_function<int, int>' is deprecated`; `'pointer_to_binary_function<int, int, int>' is deprecated`; `'ptr_fun<int, int>' is deprecated`; `'ptr_fun<int, int, int>' is deprecated`; ... .

## Test/Build Signals
This is a clang verify-style negative test; expected diagnostics in comments are the success condition. Lit directives present: UNSUPPORTED: c++03; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX17_REMOVED_BINDERS.
