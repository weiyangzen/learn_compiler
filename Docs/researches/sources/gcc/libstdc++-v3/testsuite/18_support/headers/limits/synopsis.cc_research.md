# Research: sources/gcc/libstdc++-v3/testsuite/18_support/headers/limits/synopsis.cc

## Purpose
Restates declarations for `<limits>` to catch signature or availability drift against the standard synopsis.

## Important APIs/Data Structures
- Local types used to shape the test: `T`, `numeric_limits`, `float_round_style`, `float_denorm_style`.

## Control Flow
- There is no runtime path; the DejaGNU `compile` action is itself the test.

## Dependencies
- Direct includes: `limits`.
- Harness/build constraints: `dg-require-normal-namespace ""`.
- The library surface under test is `<limits>`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `<limits>`.

## Risks
- Header-surface tests are vulnerable to namespace pollution, macro leakage, signature drift, and accidental dependency on nonstandard transitive includes.

## Test/Build Signals
- Primary harness action: `compile`.
- Relevant DejaGNU directives: `dg-do compile`, `dg-require-normal-namespace ""`.
