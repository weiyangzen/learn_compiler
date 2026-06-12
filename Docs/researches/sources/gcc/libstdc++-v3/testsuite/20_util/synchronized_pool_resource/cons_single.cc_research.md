# Research: sources/gcc/libstdc++-v3/testsuite/20_util/synchronized_pool_resource/cons_single.cc

## Purpose
Runs the constructor test body from `cons.cc` without adding `-pthread`.

## Important APIs/data structures
- Textual inclusion of `./cons.cc`.
- Inherited constructor and trait checks from the included test file.

## Control flow
- No independent logic is defined here.
- The included `cons.cc` supplies all test functions and `main()`.

## Dependencies
- All functional dependencies come from `cons.cc`.
- This wrapper depends on the include path and DejaGnu configuration only.

## Integration points
- Adds build-matrix coverage for synchronized pool constructor behavior in a single-thread-flag configuration.
- Mirrors the `*_single.cc` pattern used elsewhere in the PMR tests.

## Risks
- Wrapper semantics can drift only if `cons.cc` changes; there is no local protection against accidental scope expansion or reduction.
- Failures need to be diagnosed in the included file rather than this wrapper.

## Test/build signals
- `// { dg-do run { target c++17 } }` with `dg-require-gthreads`.
- Success indicates the shared constructor tests pass without extra pthread options.
