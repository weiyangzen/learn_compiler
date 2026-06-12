# Research: sources/gcc/libstdc++-v3/testsuite/18_support/headers/exception/synopsis.cc

## Purpose
Restates declarations for `<exception>` to catch signature or availability drift against the standard synopsis. Expected warnings are part of the observable contract, not incidental output.

## Important APIs/Data Structures
- Local types used to shape the test: `exception`, `bad_exception`.

## Control Flow
- There is no runtime path; the DejaGNU `compile (target { c++11 && { ! c++23` action is itself the test.
- Diagnostic flow also matters because the test is preserving expected warning behavior.

## Dependencies
- Direct includes: `exception`.
- The library surface under test is `<exception>`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `<exception>`.

## Risks
- Warning-preservation tests are sensitive to GCC warning-policy changes, attribute handling, deprecation status, and nodiscard wording.
- Header-surface tests are vulnerable to namespace pollution, macro leakage, signature drift, and accidental dependency on nonstandard transitive includes.

## Test/Build Signals
- Primary harness action: `compile (target { c++11 && { ! c++23`.
- Relevant DejaGNU directives: `dg-do compile { target { c++11 && { ! c++23`, `dg-warning "deprecated" { target c++11`.
- Expected-warning cases rely on `dg-warning` or `dg-bogus` markers as part of the contract.
