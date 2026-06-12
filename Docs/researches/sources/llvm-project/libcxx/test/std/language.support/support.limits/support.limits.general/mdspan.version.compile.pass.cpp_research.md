# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/mdspan.version.compile.pass.cpp

## Purpose
This generated compile-pass test validates the feature-test macros exposed by `<mdspan>`. It covers the original C++23 mdspan feature and C++26 extensions such as aligned accessors, freestanding mdspan, and submdspan.

## Important APIs and data structures
The macros under test are `__cpp_lib_mdspan`, `__cpp_lib_aligned_accessor`, `__cpp_lib_freestanding_mdspan`, and `__cpp_lib_submdspan`. The expected values are `202207L` for C++23 mdspan, `202406L` for the C++26 mdspan update, `202411L` for aligned accessors, `202311L` for freestanding mdspan, and `202306L` for submdspan.

## Control flow
The file includes `<mdspan>` and `test_macros.h`, then branches on `TEST_STD_VER`. Modes before C++23 reject all mdspan-related macros. C++23 requires `__cpp_lib_mdspan == 202207L` and rejects C++26-only macros. C++26-or-later requires updated mdspan and aligned accessor support, while `_LIBCPP_VERSION` guards reject freestanding mdspan and submdspan when libc++ has not implemented them.

## Dependencies
Dependencies are `<mdspan>`, `test_macros.h`, generated support-limits metadata, and libc++ implementation gates expressed through `_LIBCPP_VERSION`.

## Integration points
This source connects the mdspan header to the support-limits matrix and `<version>` macro reporting. It also captures implementation-status exceptions for features that are standardized but not yet enabled in libc++.

## Risks
The major risk is overstating C++26 mdspan support. Several related macros can be standardized independently, so a single header may need to advertise implemented pieces while suppressing missing pieces. Incorrect values would break code that distinguishes C++23 and C++26 mdspan revisions.

## Test/build signals
Passing compilation confirms the active dialect and libc++ configuration expose only the supported mdspan macros. Failures are compile-time `#error` diagnostics naming the missing, unexpected, or wrong-valued macro.
