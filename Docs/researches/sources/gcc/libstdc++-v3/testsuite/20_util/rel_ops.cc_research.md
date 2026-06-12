# Research: sources/gcc/libstdc++-v3/testsuite/20_util/rel_ops.cc

## Purpose
Checks that the legacy `std::rel_ops` helpers synthesize the expected complementary comparison operators from user-provided `==` and `<`.
This is a compile-time semantic coverage; The file is compile-only and expresses the contract through type formation, `static_assert`, or overload-resolution checks.

## Important APIs/Data Structures
- Primary library surface: `std::rel_ops`.
- Public headers under test: `<utility>`, `<vector>`.
- Test entry points/helpers: `test01()`.

## Control Flow
- `main()` dispatches to `test01()`.

## Dependencies
- Standard library dependencies: `<utility>`, `<vector>`.
- Harness directives influence the build with `"-Wno-unused-result"`.

## Integration Points
- The test integrates at the public-header level only, which is intentional because testsuite coverage is supposed to model user-facing inclusion patterns.

## Risks
- Warning expectations can become noisy when deprecation or target-specific diagnostics change shape.

## Test/Build Signals
- Harness mode: `compile`.
- Language mode signal: `c++20`.
