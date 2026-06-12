# Research: sources/gcc/libstdc++-v3/testsuite/19_diagnostics/headers/system_error/std_c++0x_neg.cc

## Purpose
Exercises a focused conformance property of `<system_error>`. The test is intentionally negative and passes only when the compiler rejects the annotated misuse.

## Important APIs/Data Structures
- The file is deliberately small and encodes its contract mostly through inclusion, declarations, and whether the translation unit is accepted by the harness.

## Control Flow
- There is no runtime path; the DejaGNU `compile (target c++98_only` action is itself the test.
- For negative cases, the intended end state is a compiler diagnostic at the annotated expressions or declarations.

## Dependencies
- Direct includes: `system_error`.
- Harness/build constraints: `dg-options "-std=gnu++98"`.
- The library surface under test is `<system_error>`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `<system_error>`.

## Risks
- Negative tests are tied to specific rejection sites, so front-end diagnostic wording or overload-resolution notes can require maintenance even when semantics are unchanged.
- Header-surface tests are vulnerable to namespace pollution, macro leakage, signature drift, and accidental dependency on nonstandard transitive includes.

## Test/Build Signals
- Primary harness action: `compile (target c++98_only`.
- Relevant DejaGNU directives: `dg-options "-std=gnu++98"`, `dg-do compile { target c++98_only`, `dg-error "ISO C.. 2011" "" { target *-*-*`.
- Expected-failure cases rely on `dg-error` markers to prove the compiler rejects the intended misuse.
