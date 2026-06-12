# Research: sources/gcc/libstdc++-v3/testsuite/27_io/ios_base/failure/error_code.cc

## Purpose
- This file verifies that `std::ios_base::failure` carries the expected `std::error_code` and that the iostream category wiring is stable.

## Important APIs/Data Structures
- Helper entry points: `test01`, `get_iostream_category`, `test02` and `main`.
- Key library APIs under test include `std::ios_base::failure`, `std::error_code`, `std::io_errc::stream`.
- The libstdc++ testsuite assertion macro `VERIFY` is the main oracle for runtime behavior (5 checks).

## Control Flow
- `main` dispatches to `test01`, `get_iostream_category`, `test02`, which each isolate one regression scenario.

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
