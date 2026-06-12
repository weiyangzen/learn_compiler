# Research: sources/gcc/libstdc++-v3/testsuite/std/format/functions/vformat_to.cc

## Purpose
Exercises `std::vformat_to` with erased argument lists and move-only output iterators.

## Important APIs/Data Structures
Important APIs are `std::vformat_to`, `std::make_format_args`, `std::make_wformat_args`, and the local `move_only_iterator<C>` that wraps a back inserter.

## Control Flow
`test_move_only` builds narrow and wide argument packs, formats through move-only iterators into strings, checks the deduced return type matches the iterator type, and verifies the produced text; `main` only runs that helper.

## Dependencies
It depends on `<format>`, `<string>`, `<iterator>`, and `testsuite_hooks.h`.

## Integration Points
This is the erased-arguments analogue of the `format_to` iterator tests and validates the shared formatter backend through the varargs-style API.

## Risks
The test only covers a single formatting shape, so more complex `vformat_to` iterator interactions would need separate coverage.

## Test/Build Signals
Runtime success means both the type `static_assert`s and the output `VERIFY` checks passed.
