# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/start_lifetime_as/start_lifetime_as.cc

## Purpose
Exercises `std::start_lifetime_as` and `std::start_lifetime_as_array` across cv-qualified pointers, arrays, null pointers, and bit-cast-compatible object representations.

## Important APIs/Data Structures
- Key APIs: `std::start_lifetime_as`, `std::start_lifetime_as_array`.
- Local helper types/aliases: `S`, `T`.
- Allocator scaffolding from `testsuite_allocator.h` supplies tracker, unequal, default-init, or propagating allocators so allocation paths can be asserted.

## Control Flow
`main()` drives the scenario by calling `test01()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<bit>`, `<memory>`, `<testsuite_hooks.h>`, `<testsuite_allocator.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.
- `testsuite_allocator.h` provides allocator personalities and counters used as behavioral oracles.

## Integration Points
The test connects core object-lifetime rules to libstdc++’s `<memory>` entry points and uses `bit_cast`-compatible layouts as a behavioral oracle.

## Risks
The test assumes exact object-representation reinterpretation rules, so UB-adjacent changes or overly aggressive optimization work would be high risk.

## Test/Build Signals
- `dg-do run` in C++23 mode.
- `VERIFY` count: 18; `static_assert` count: 0.
