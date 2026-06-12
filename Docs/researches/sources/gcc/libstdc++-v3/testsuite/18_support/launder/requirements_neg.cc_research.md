# Research: sources/gcc/libstdc++-v3/testsuite/18_support/launder/requirements_neg.cc

## Purpose
Exercises `std::launder` in a `compile (target c++17` libstdc++ testsuite case. The test is intentionally negative and passes only when the compiler rejects the annotated misuse.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::launder`.
- Helper routines or named test entry points: `test01`.

## Control Flow
- The file organizes its checks around `test01()`.
- There is no runtime path; the DejaGNU `compile (target c++17` action is itself the test.
- For negative cases, the intended end state is a compiler diagnostic at the annotated expressions or declarations.

## Dependencies
- Direct includes: `new`.
- The library surface under test is `std::launder`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `std::launder`.

## Risks
- Negative tests are tied to specific rejection sites, so front-end diagnostic wording or overload-resolution notes can require maintenance even when semantics are unchanged.
- Warning-preservation tests are sensitive to GCC warning-policy changes, attribute handling, deprecation status, and nodiscard wording.

## Test/Build Signals
- Primary harness action: `compile (target c++17`.
- Relevant DejaGNU directives: `dg-do compile { target c++17`, `dg-error "here"`, `dg-error "here"`, `dg-error "here"`, `dg-error "here"`, `dg-error "here"`, `dg-error "here"`, `dg-error "std::launder argument must not be a void pointer" "" { target *-*-*`.
- Expected-failure cases rely on `dg-error` markers to prove the compiler rejects the intended misuse.
- Expected-warning cases rely on `dg-warning` or `dg-bogus` markers as part of the contract.
