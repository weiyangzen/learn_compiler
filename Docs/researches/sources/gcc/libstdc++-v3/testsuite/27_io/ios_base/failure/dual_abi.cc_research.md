# Research: sources/gcc/libstdc++-v3/testsuite/27_io/ios_base/failure/dual_abi.cc

## Purpose
- This runtime regression checks that `std::ios_base::failure` thrown by stream operations behaves correctly across the old ABI setting, including RTTI-visible type identity and catchability.

## Important APIs/Data Structures
- Helper entry points: `test01`, `test02` and `main`.
- Key library APIs under test include `std::system_error`.
- The libstdc++ testsuite assertion macro `VERIFY` is the main oracle for runtime behavior (6 checks).

## Control Flow
- `main` dispatches to `test01`, `test02`, which each isolate one regression scenario.
- Negative paths are validated by deliberately triggering failures and checking the caught exception category or state bit.

## Dependencies
- Primary standard headers: `<fstream>`, `<system_error>`, `<testsuite_hooks.h>`.
- Testsuite support comes from `<testsuite_hooks.h>`.

## Integration Points
- The file is integrated into the `libstdc++-v3` DejaGnu testsuite and uses source-local directives to declare how it should be built or run.
- It specifically covers the iostream library surface area, so regressions here usually map directly to observable standard-library user behavior.
- Build/run gating is encoded in DejaGnu directives such as `// { dg-options "-D_GLIBCXX_USE_CXX11_ABI=0" }`, `// { dg-require-effective-target rtti }`.

## Risks
- `what()` wording and exception layout are partly implementation-defined, so ABI, small-string, or allocation changes can break these tests without any source-level API change.

## Test/Build Signals
- DejaGnu directives: `// { dg-options "-D_GLIBCXX_USE_CXX11_ABI=0" }`, `// { dg-do run { target c++11 } }`, `// { dg-require-effective-target rtti }`.
