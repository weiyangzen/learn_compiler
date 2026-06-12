# Research: sources/gcc/libstdc++-v3/testsuite/20_util/variant/hash_abi.cc

## Purpose
This compile-time test validates a `std::variant` regression, ABI property, or conformance rule using `static_assert`, explicit instantiation, or successful parsing in c++17 mode.

## Important APIs/Data Structures
Primary headers: `<variant>`. Local test data structures and helpers include structs `H, HX, S`. Key validation primitives: `static_assert`. Notable standard types used here: `std::hash`, `std::size_t`, `std::variant`.

## Control Flow
The file has no runtime control path; translation succeeds or fails based on template instantiation alone. The control flow is mostly compile-time, centered on 13 `static_assert` checks.

## Dependencies
The source depends on `<variant>`. It is gated for c++17.

## Integration Points
It exercises the interaction between `variant` and constructors, assignment, exceptions, hashing, constant initialization, or ABI-sensitive layout guarantees.

## Risks
ABI-focused checks can fail after otherwise legitimate layout or symbol changes, so they need coordinated updates with ABI policy.

## Test/Build Signals
The testsuite directive is `compile` in c++17 mode. A pass means the translation unit compiles cleanly with the selected language mode. Compile-time success is dominated by `static_assert` satisfaction.
