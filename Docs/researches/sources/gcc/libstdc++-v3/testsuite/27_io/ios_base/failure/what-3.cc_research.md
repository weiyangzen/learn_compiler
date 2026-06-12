# Research: sources/gcc/libstdc++-v3/testsuite/27_io/ios_base/failure/what-3.cc

## Purpose
- This file is part of the `ios_base::failure` cluster and focuses on `what()` message construction, copying, and storage/lifetime edge cases.

## Important APIs/Data Structures
- Helper entry points: `allocate_on_stack`, `test04` and `main`.
- Key library APIs under test include `std::ios_base::failure`.
- The libstdc++ testsuite assertion macro `VERIFY` is the main oracle for runtime behavior (4 checks).
- Historical regression markers present in comments or names: `1972`.

## Control Flow
- `main` dispatches to `allocate_on_stack`, `test04`, which each isolate one regression scenario.

## Dependencies
- Primary standard headers: `<string>`, `<ios>`, `<cstring>`, `<testsuite_hooks.h>`.
- Testsuite support comes from `<testsuite_hooks.h>`.

## Integration Points
- The file is integrated into the `libstdc++-v3` DejaGnu testsuite and uses source-local directives to declare how it should be built or run.
- It specifically covers the iostream library surface area, so regressions here usually map directly to observable standard-library user behavior.

## Risks
- `what()` wording and exception layout are partly implementation-defined, so ABI, small-string, or allocation changes can break these tests without any source-level API change.

## Test/Build Signals
- There are no explicit DejaGnu directives in the file, so it inherits the testsuite defaults for this directory.
