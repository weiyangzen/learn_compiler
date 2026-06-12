# Research: sources/llvm-project/libcxx/test/libcxx/depr/depr.auto.ptr/auto.ptr/auto_ptr.depr_in_cxx11.verify.cpp

## Purpose
Covers libc++ availability and warning behavior for deprecated `std::auto_ptr` across C++ dialect boundaries.

## Important APIs/Data Structures
Important APIs/data structures include `std::auto_ptr`, `std::auto_ptr_ref`. Expected diagnostics, when present, are part of the public libc++ compatibility contract tested here.

## Control Flow
Control flow is compile-time diagnostic driven: the file intentionally names deprecated or disabled APIs and relies on `expected-warning`/`expected-error` comments to match clang output.

## Dependencies
Depends on `<memory>`, `"test_macros.h"` and libc++ test macros when dialect gates or warning controls are needed.

## Integration Points
These files integrate with libc++ deprecation and ABI-compatibility coverage. They protect both the presence of compatibility shims and the diagnostics users see as standards modes advance.

## Risks
The tests are sensitive to dialect flags, `_LIBCPP_ENABLE_CXX17_REMOVED_*` feature toggles, warning category wording, and whether a name is absent, deprecated, or intentionally resurrected by libc++ compatibility macros. Expected diagnostics include: `'auto_ptr<int>' is deprecated`; `'auto_ptr<void>' is deprecated`; `'auto_ptr_ref<int>' is deprecated`.

## Test/Build Signals
This is a clang verify-style negative test; expected diagnostics in comments are the success condition. Lit directives present: UNSUPPORTED: c++03; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX17_REMOVED_AUTO_PTR.
