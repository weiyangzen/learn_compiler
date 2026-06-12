# Research: sources/llvm-project/libcxx/test/libcxx-03/atomics/atomics.syn/incompatible_with_stdatomic.verify.cpp

## Purpose
Verify test that C stdatomic.h and C++ atomic are diagnosed as incompatible in pre-C++23 modes. This report is scoped only to this listed source file, which is a verify diagnostic test.

## Important APIs/Data Structures
Direct includes or include templates: `<stdatomic.h>`, `<atomic>`.

## Control Flow
The source intentionally instantiates invalid or boundary-case APIs and relies on 1 expected diagnostic annotations to confirm the compiler reports the intended errors or warnings.

## Dependencies
Lit directives: `UNSUPPORTED: no-threads`, `REQUIRES: c++03 || c++11 || c++14 || c++17 || c++20`, `XFAIL: clang-modules-build`, `ADDITIONAL_COMPILE_FLAGS: -Xclang -verify-ignore-unexpected=error -Xclang -verify-ignore-unexpected=warning`. Header dependencies are visible from includes: `<stdatomic.h>`, `<atomic>`.

## Integration Points
Integrates with libc++ atomics header and diagnostic coverage, including C/C++ atomics boundary cases. It contributes coverage from `sources/llvm-project/libcxx/test/libcxx-03/atomics/atomics.syn` without requiring analysis of neighboring files beyond the named includes and lit metadata visible in this source.

## Risks
Feature gating is part of the contract; running in the wrong configuration can look like a regression or can hide real coverage. Expected diagnostic text and overload selection are maintenance-sensitive.

## Test/Build Signals
Passing means the verify runner sees the expected 1 diagnostic annotations and no unexpected diagnostics. The listed REQUIRES, UNSUPPORTED, XFAIL, RUN, FILE_DEPENDENCIES, and ADDITIONAL_COMPILE_FLAGS lines define the expected build signal.
