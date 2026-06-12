# Research: sources/gcc/libstdc++-v3/testsuite/20_util/synchronized_pool_resource/release_single.cc

## Purpose
Runs the `release.cc` lifecycle tests without adding `-pthread`.

## Important APIs/data structures
- Textual inclusion of `./release.cc`.
- Inherited release and destructor scenarios from the shared test body.

## Control flow
- The file delegates entirely to the included `release.cc`, which supplies `main()` and all test cases.

## Dependencies
- Functional dependencies are inherited from `release.cc`.
- Local dependencies are limited to the DejaGnu wrapper configuration.

## Integration points
- Adds a build-configuration variant for synchronized pool cleanup behavior, matching the `*_single.cc` pattern in this directory.

## Risks
- No local logic exists, so coverage is only as precise as the included source.
- Failures must be interpreted through `release.cc`, not this wrapper.

## Test/build signals
- `// { dg-do run { target c++17 } }` with `dg-require-gthreads`.
- Passing indicates the shared release tests succeed in the non-`-pthread` configuration.
