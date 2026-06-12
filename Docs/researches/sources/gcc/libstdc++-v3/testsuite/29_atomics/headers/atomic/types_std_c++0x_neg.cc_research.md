# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/headers/atomic/types_std_c++0x_neg.cc

## Purpose
This testcase validates the header-level contract for `<atomic>` or `<stdatomic.h>`, such as availability, macros, type aliases, or language-version gating. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values.

## Important APIs/Data Structures
Headers under test: `<atomic>`. Key library types/specializations: `atomic_flag`.

## Control Flow
The test is structured as helper routines such as `test01`, and successful compilation of those routines is the main acceptance criterion. For negative coverage, control flow ends at the expected compiler diagnostic instead of a successful translation.

## Dependencies
Included headers: `<atomic>`. DejaGNU directives: `dg-do compile { target c++11 }`.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior. Negative tests only cover the specific rejected form encoded here; nearby invalid forms can still go untested.

## Test/Build Signals
Directive summary: `dg-do compile { target c++11 }`. Diagnostic signal: the testcase expects a specific compiler error rather than a successful translation. Build signal: success is determined without a standalone runtime entry point.
