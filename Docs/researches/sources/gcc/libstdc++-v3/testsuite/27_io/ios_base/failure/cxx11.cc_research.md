# Research: sources/gcc/libstdc++-v3/testsuite/27_io/ios_base/failure/cxx11.cc

## Purpose
- This runtime test checks the C++11-era `std::ios_base::failure` type, especially inheritance from `std::system_error`, constructor behavior, and preservation of the user-facing message.

## Important APIs/Data Structures
- Helper entry points: `test01`, `E`, `test02` and `main`.
- Local types used to model edge conditions: `E`.
- Key library APIs under test include `std::ios_base::failure`, `std::system_error`, `std::io_errc::stream`.
- The libstdc++ testsuite assertion macro `VERIFY` is the main oracle for runtime behavior (2 checks).
- `static_assert` is used to force compile-time validation (1 assertion(s)).

## Control Flow
- `main` dispatches to `test01`, `E`, `test02`, which each isolate one regression scenario.

## Dependencies
- Primary standard headers: `<ios>`, `<testsuite_hooks.h>`.
- Testsuite support comes from `<testsuite_hooks.h>`.

## Integration Points
- The file is integrated into the `libstdc++-v3` DejaGnu testsuite and uses source-local directives to declare how it should be built or run.
- It specifically covers the iostream library surface area, so regressions here usually map directly to observable standard-library user behavior.

## Risks
- `what()` wording and exception layout are partly implementation-defined, so ABI, small-string, or allocation changes can break these tests without any source-level API change.

## Test/Build Signals
- DejaGnu directives: `// { dg-do run { target c++11 } }`.
