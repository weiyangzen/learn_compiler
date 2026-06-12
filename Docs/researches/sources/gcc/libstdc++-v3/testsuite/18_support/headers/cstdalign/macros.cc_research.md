# Research: sources/gcc/libstdc++-v3/testsuite/18_support/headers/cstdalign/macros.cc

## Purpose
Checks macro visibility, deprecation behavior, or preprocessing semantics for `<cstdalign>`. The test is intentionally negative and passes only when the compiler rejects the annotated misuse.

## Important APIs/Data Structures
- The file is deliberately small and encodes its contract mostly through inclusion, declarations, and whether the translation unit is accepted by the harness.

## Control Flow
- There is no runtime path; the DejaGNU `preprocess` action is itself the test.
- For negative cases, the intended end state is a compiler diagnostic at the annotated expressions or declarations.

## Dependencies
- Direct includes: `cstdalign`.
- Harness/build constraints: `dg-options "-D_GLIBCXX_USE_DEPRECATED=0 -Wdeprecated"`.
- The library surface under test is `<cstdalign>`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `<cstdalign>`.

## Risks
- Negative tests are tied to specific rejection sites, so front-end diagnostic wording or overload-resolution notes can require maintenance even when semantics are unchanged.
- Warning-preservation tests are sensitive to GCC warning-policy changes, attribute handling, deprecation status, and nodiscard wording.
- Header-surface tests are vulnerable to namespace pollution, macro leakage, signature drift, and accidental dependency on nonstandard transitive includes.

## Test/Build Signals
- Primary harness action: `preprocess`.
- Relevant DejaGNU directives: `dg-options "-D_GLIBCXX_USE_DEPRECATED=0 -Wdeprecated"`, `dg-do preprocess`, `dg-error "ISO C.. 2011" "" { target c++98_only`, `dg-warning "deprecated" "" { target c++17_only`, `dg-error "not a standard header" "" { target c++20`.
- Expected-failure cases rely on `dg-error` markers to prove the compiler rejects the intended misuse.
- Expected-warning cases rely on `dg-warning` or `dg-bogus` markers as part of the contract.
