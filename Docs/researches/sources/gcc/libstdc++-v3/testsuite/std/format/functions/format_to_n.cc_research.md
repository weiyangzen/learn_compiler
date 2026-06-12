# Research: sources/gcc/libstdc++-v3/testsuite/std/format/functions/format_to_n.cc

## Purpose
Validates truncating output semantics for `std::format_to_n`, including locale-aware formatting, move-only iterators, and a specific return-value regression.

## Important APIs/Data Structures
Key APIs are `std::format_to_n`, the returned `(iterator, size)` pair, locale `numpunct` customizations, and the local `move_only_iterator` wrapper.

## Control Flow
`test` and `test_wchar` verify truncated buffer writes and full output length reporting, `test_move_only` does the same through move-only back inserters, `test_pr110990` checks pointer advancement for short outputs, and `main` runs each helper.

## Dependencies
It includes `<format>`, `<vector>`, and `testsuite_hooks.h`.

## Integration Points
This is the bounded-output counterpart to `format_to.cc` and checks the same formatting machinery under truncation rules.

## Risks
Return-value semantics are easy to get subtly wrong, especially with truncated output and move-only iterators, so this file guards a delicate part of the API.

## Test/Build Signals
Runtime success requires both the produced prefix and the reported full length to match expectations in every helper.
