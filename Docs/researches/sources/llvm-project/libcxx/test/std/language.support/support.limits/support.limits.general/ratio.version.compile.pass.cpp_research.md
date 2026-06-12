# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/ratio.version.compile.pass.cpp

## Purpose
This generated compile-pass test verifies the feature-test macro exposed by `<ratio>`. It checks the C++26 ratio update signal.

## Important APIs and data structures
The only macro under test is `__cpp_lib_ratio`, expected to be `202306L` in C++26-or-later mode. It represents updated ratio library support.

## Control flow
The file includes `<ratio>` and `test_macros.h`. All branches through C++23 reject `__cpp_lib_ratio`; the post-C++23 branch requires the macro and checks the exact `202306L` value.

## Dependencies
Dependencies are `<ratio>`, `test_macros.h`, and generated support-limits metadata. There are no unsupported lit annotations or libc++-specific implementation guards in this file.

## Integration points
This source plugs `<ratio>` into the support-limits feature-test matrix and must stay consistent with `<version>` macro reporting for the same feature.

## Risks
Because the macro is C++26-only in this test, the main risks are premature exposure in older dialects or failure to update `<ratio>` when the implementation supports the new standard feature.

## Test/build signals
Compilation passing means the macro is absent through C++23 and present with value `202306L` after C++23. Any deviation triggers `#error`.
