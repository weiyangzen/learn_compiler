# Research: sources/gcc/libstdc++-v3/testsuite/std/format/functions/format_to.cc

## Purpose
Exercises `std::format_to` for ordinary buffers, locale-aware output, move-only output iterators, and one pointer-to-byte regression path.

## Important APIs/Data Structures
Important APIs are `std::format_to`, locale facets `std::numpunct<char>` and `std::numpunct<wchar_t>`, and the local `move_only_iterator<I>` wrapper around back inserters.

## Control Flow
`test` and `test_wchar` check direct buffer output and locale grouping, `test_move_only` verifies move-only output iterators for `char` and `wchar_t`, `test_pr110917` confirms `unsigned char*` output works, and `main` runs all four helpers.

## Dependencies
It depends on `<format>`, `<locale>`, `<vector>`, `<cstring>`, and `testsuite_hooks.h`.

## Integration Points
This is a runtime integration test for one member of the output-iterator formatting family and its locale plumbing.

## Risks
The move-only iterator is intentionally minimal, so internal assumptions about iterator category or copyability are likely regression points; locale grouping output is also formatting-backend sensitive.

## Test/Build Signals
The `dg-do run` directive plus the buffer-position and content `VERIFY` calls are the main signals.
