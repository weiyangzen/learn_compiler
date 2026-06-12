# Research: sources/gcc/libstdc++-v3/testsuite/ext/vstring/modifiers/assign/move_assign.cc

## Purpose
- This file exercises the legacy `__gnu_cxx::__vstring` extension, covering one focused API area such as construction, element access, modifiers, iterators, hashing, exception guarantees, or explicit instantiation requirements.

## Important APIs/Data Structures
- `__gnu_cxx::__vstring`
- `VERIFY(...)` assertions from `testsuite_hooks.h`
- local test entry points/functions: `test01`, `test02`, `main`
- assertion expressions that compare observed values to expected stream, container, or conversion state

## Control Flow
- `main` delegates to focused helpers (`test01, test02`), so setup and assertions stay isolated by scenario.
- The scenario is intentionally narrow: create one or more `__vstring` values, invoke the API under test, and compare the resulting contents, types, or exception behavior to the expected contract.
- The file contains 2 `VERIFY` checks, so most behavioral validation happens through direct boolean assertions rather than golden-file output.

## Dependencies
- Direct headers: `ext/vstring.h`, `<utility>`, `<testsuite_hooks.h>`
- Harness directives: `// { dg-do run { target c++11 } }`; `// { dg-require-string-conversions "" }`; `// { dg-prune-output "\\\[-Wfree-nonheap-object" }`
- Depends on libstdc++ testsuite assertion macros from `testsuite_hooks.h`.

## Integration Points
- Targets the non-standard `ext/vstring` implementation, which mirrors many `basic_string` APIs while preserving historical GNU extension behavior.

## Risks
- `__vstring` is an extension with legacy semantics, so regressions can come from changes made for `std::string` that are not fully mirrored here.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++11 } }`
- Contains 2 runtime `VERIFY` assertions.
- Guarded by `dg-require-string-conversions`, reflecting dependence on libstdc++ string conversion support.
- Requires C++11 support for compilation or execution.
