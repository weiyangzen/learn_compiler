# Research: sources/gcc/libstdc++-v3/testsuite/abi/demangle/regression/old.cc

## Purpose
- Tests a previously reported demangler regression or compatibility edge case.
- Primary assertions cover 1 active demangle expectation(s) in this file.

## Important APIs/Data Structures
- Includes `<testsuite_hooks.h>` and relies on `__gnu_test::verify_demangle` as the central assertion helper.
- `verify_demangle("St9bad_alloc", "std::bad_alloc")` is the operative check.

## Control Flow
- `main` enters `using namespace __gnu_test;` and invokes the demangle helper with fixed string literals.
- The file succeeds or fails entirely through those literal-to-literal comparisons; there are no dynamic inputs or shared fixtures.

## Dependencies
- Depends on the libstdc++ demangler test helper declarations from `<testsuite_hooks.h>`.
- The file body is self-contained and uses only hard-coded strings, so there are no external fixtures or custom data structures.

## Integration Points
- Integrates with the demangler by checking mangled input `St9bad_alloc` against expected output `std::bad_alloc`.

## Risks
- Coverage is intentionally microscopic: each file usually checks one symbol spelling or one invalid-input case.

## Test/Build Signals
- These files are ordinary demangler test executables: they compile and run a tiny `main` with fixed expectations.
- Bug-numbered filenames such as `3111-*`, `7986-*`, `8897`, and `cw-*` are the main signal that the file protects a previously observed failure mode.
