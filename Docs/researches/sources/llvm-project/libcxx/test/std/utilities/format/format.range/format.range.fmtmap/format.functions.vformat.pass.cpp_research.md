# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.fmtmap/format.functions.vformat.pass.cpp

## Purpose
This runtime test validates map range formatting through `std::vformat`. It uses runtime format strings and type-erased format arguments.

## Important APIs/Data Structures
The central call is `std::vformat(fmt, std::make_format_args<context_t<CharT>>(args...))`. The shared fmtmap header supplies map-like inputs and expected outputs.

## Control Flow
The `test` lambda formats and compares output. The `test_exception` lambda expects `std::format_error` and verifies the exception message. `main` runs the shared map range corpus for `char` and optional `wchar_t`.

## Dependencies
The file includes `<format>`, assertion helpers, `test_macros.h`, and `format.functions.tests.h`. It depends on `context_t<CharT>` from shared helpers for correct argument-store construction.

## Integration Points
This is the runtime-format-string counterpart to the checked `std::format` fmtmap test. It specifically exercises map range formatting through the type-erased `vformat` path.

## Risks
Expected exception messages are implementation-sensitive. Because runtime format strings are used, this driver can observe errors that checked `std::format` turns into compile-time failures.

## Test/Build Signals
The file is C++23-only, disabled for a GCC always-inline issue, `XFAIL`s for missing floating-point `to_chars`, and `XFAIL`s on LLVM libc because of missing `mkstemp`. Success requires output equality and expected `format_error` text.
