# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/polymorphic/access.cc

## Purpose
Exercises dereference and arrow access for `std::polymorphic`, including derived wrappers and const access.

## Important APIs/Data Structures
- Key APIs: `std::polymorphic`.
- Local helper types/aliases: `Polymorhpic`, `PublicBase`, `PrivateBase`.

## Control Flow
`main()` drives the scenario by calling `test_access()`, `test_all()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<memory>`, `<vector>`, `<testsuite_hooks.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.

## Integration Points
This file integrates with the C++26 `std::polymorphic` implementation, allocator test scaffolding, and erased-base/derived models to validate value semantics under type erasure.

## Risks
The main risk is silent semantic drift in a narrow standard-library corner case that still compiles cleanly.

## Test/Build Signals
- `dg-do run` in C++26 mode.
- `VERIFY` count: 5; `static_assert` count: 2.
