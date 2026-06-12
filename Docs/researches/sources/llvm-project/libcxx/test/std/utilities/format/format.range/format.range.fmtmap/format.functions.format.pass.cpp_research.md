# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.fmtmap/format.functions.format.pass.cpp

## Purpose
This runtime test validates map range formatting through the checked variadic `std::format` API. It applies a shared map-formatting corpus to narrow and optional wide character contexts.

## Important APIs/Data Structures
The target path is `std::format(fmt, args...)` where the formatted argument is a map-like range selected by `std::range_format::map`. The local `test` lambda uses `test_format_string` for compile-time checked format strings.

## Control Flow
`test` formats the input and compares output with `TEST_REQUIRE`. `test_exception` is intentionally empty because many checked-format errors are ill-formed after P2216. `main` invokes `format_tests<CharT>` from `format.functions.tests.h`.

## Dependencies
The file includes `<format>`, assertion helpers, `test_format_string.h`, and the local shared header `format.functions.tests.h`, which supplies the actual cases.

## Integration Points
This file is one front end for the shared fmtmap corpus. It verifies that compile-time checked `std::format` uses the map range formatter correctly.

## Risks
Runtime exception coverage is absent by design for this API. Most behavioral detail is delegated to the shared header, so changes there affect this test heavily.

## Test/Build Signals
The file is C++23-only, disabled for a GCC always-inline issue, `XFAIL`s for missing floating-point `to_chars`, and `XFAIL`s on LLVM libc due to missing `mkstemp`. Output mismatches fail through `TEST_REQUIRE`.
