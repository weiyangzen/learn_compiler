# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/headers/atomic/std_c++0x_neg.cc

## Purpose
This testcase validates the header-level contract for `<atomic>` or `<stdatomic.h>`, such as availability, macros, type aliases, or language-version gating. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values. The file expects a specific diagnostic, so failure means either the header is incorrectly accepted or the wrong error path is taken.

## Important APIs/Data Structures
Headers under test: `<atomic>`.

## Control Flow
Control flow is mostly at namespace scope through declarations, macros, and compile-time assertions. For negative coverage, control flow ends at the expected compiler diagnostic instead of a successful translation.

## Dependencies
Included headers: `<atomic>`. DejaGNU directives: `dg-options "-std=gnu++98"`, `dg-do compile { target c++98_only }`, `dg-error "ISO C.. 2011" "" { target *-*-* } 32`.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior. Negative tests only cover the specific rejected form encoded here; nearby invalid forms can still go untested.

## Test/Build Signals
Directive summary: `dg-options "-std=gnu++98"`, `dg-do compile { target c++98_only }`, `dg-error "ISO C.. 2011" "" { target *-*-* } 32`. Diagnostic signal: the testcase expects a specific compiler error rather than a successful translation. Build signal: success is determined without a standalone runtime entry point.
