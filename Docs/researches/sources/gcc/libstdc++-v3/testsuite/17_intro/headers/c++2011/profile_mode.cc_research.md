# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/headers/c++2011/profile_mode.cc

## Purpose
This compile-only test ensures that defining `_GLIBCXX_PROFILE` in modern header modes does not unexpectedly alter the behavior of ordinary public headers such as `<vector>`.

## Important APIs/Data Structures
The only exercised surface is macro definition followed by `<vector>` inclusion.

## Control Flow
The preprocessor sets `_GLIBCXX_PROFILE`, then the compiler parses `<vector>`. Success indicates the macro is ignored or handled safely in this context.

## Dependencies
Dependencies are `<vector>` and the dg compile driver.

## Integration Points
It protects against stale profiling-mode hooks leaking into current public header behavior.

## Risks
Narrow scope; only one representative header is included, so other profile-related regressions would need separate tests.

## Test/Build Signals
Compile-only signal: // { dg-options "-std=gnu++11" }; // { dg-do compile { target c++11 } }.
