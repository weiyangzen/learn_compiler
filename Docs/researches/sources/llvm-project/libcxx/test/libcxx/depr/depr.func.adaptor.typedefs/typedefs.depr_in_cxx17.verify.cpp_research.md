# Research: sources/llvm-project/libcxx/test/libcxx/depr/depr.func.adaptor.typedefs/typedefs.depr_in_cxx17.verify.cpp

## Purpose
Verifies warnings for deprecated typedefs in standard function object/adaptor types.

## Important APIs/Data Structures
Important APIs/data structures include `std::map`, `std::hash`, `std::less`, `std::logical_not`, `std::multimap`, `std::optional`, `std::owner_less`, `std::plus`, `std::shared_ptr`, `std::unique_ptr`, `std::weak_ptr`. Expected diagnostics, when present, are part of the public libc++ compatibility contract tested here.

## Control Flow
Control flow is compile-time diagnostic driven: the file intentionally names deprecated or disabled APIs and relies on `expected-warning`/`expected-error` comments to match clang output.

## Dependencies
Depends on `<functional>`, `<map>`, `<memory>`, `<optional>`, `<utility>`, `"test_macros.h"` and libc++ test macros when dialect gates or warning controls are needed.

## Integration Points
These files integrate with libc++ deprecation and ABI-compatibility coverage. They protect both the presence of compatibility shims and the diagnostics users see as standards modes advance.

## Risks
The tests are sensitive to dialect flags, `_LIBCPP_ENABLE_CXX17_REMOVED_*` feature toggles, warning category wording, and whether a name is absent, deprecated, or intentionally resurrected by libc++ compatibility macros. Expected diagnostics include: `is deprecated`; `is deprecated`; `is deprecated`; `is deprecated`; ... .

## Test/Build Signals
This is a clang verify-style negative test; expected diagnostics in comments are the success condition. Lit directives present: UNSUPPORTED: c++03, c++11, c++14; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_BINDER_TYPEDEFS.
