# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.fmtset/format.functions.format.pass.cpp

## Purpose
This runtime test validates set range formatting through the checked variadic `std::format` API. It mirrors the map format-function driver but targets `range_format::set`.

## Important APIs/Data Structures
The central call is `std::format(fmt, args...)` with set-like range arguments supplied by `format.functions.tests.h` in the fmtset directory context. The local `test` lambda accepts `test_format_string` to preserve checked-format-string semantics.

## Control Flow
`test` formats and compares output through `TEST_REQUIRE`. `test_exception` is empty because checked format strings make many invalid cases compile-time failures after P2216. `main` runs `format_tests<CharT>` for `char` and optional `wchar_t`.

## Dependencies
The file includes `<format>`, assertion helpers, `test_format_string.h`, `test_macros.h`, and the local shared `format.functions.tests.h` for set cases.

## Integration Points
This file is the `std::format` driver for set range formatting. It verifies that checked public formatting dispatches to the set range formatter and matches the shared set-format expectations.

## Risks
Exception behavior is intentionally not exercised here. Behavioral breadth depends on the included shared set test header, not this small driver.

## Test/Build Signals
The file is C++23-only, disabled for a GCC always-inline issue, `XFAIL`s for missing floating-point `to_chars`, and `XFAIL`s on LLVM libc for missing `mkstemp`. Output mismatch fails through `TEST_REQUIRE`.
