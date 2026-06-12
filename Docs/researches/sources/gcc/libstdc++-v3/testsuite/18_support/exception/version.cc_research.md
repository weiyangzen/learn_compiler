# Research: sources/gcc/libstdc++-v3/testsuite/18_support/exception/version.cc

## Purpose
This preprocess-only C++26 test verifies that `<exception>` defines `__cpp_lib_constexpr_exceptions` and that the macro value is at least the expected revision.

## Important APIs/Data Structures
The only API under test is the feature-test macro exposed by `<exception>`, checked via `#ifndef`/`#elif` and `#error`.

## Control Flow
The preprocessor includes `<exception>`, then evaluates the macro checks. Any missing or outdated macro value causes failure immediately.

## Dependencies
Dependencies are `<exception>`, C++26 mode, and an ABI requirement expressed by the dg directives.

## Integration Points
It protects standardized feature-test macro reporting for new constexpr exception support.

## Risks
Macro-only scope; it does not validate the underlying constexpr behavior itself.

## Test/Build Signals
Preprocess signal: // { dg-do preprocess { target c++26 } }; // { dg-add-options no_pch }; // { dg-require-effective-target cxx11_abi }.
