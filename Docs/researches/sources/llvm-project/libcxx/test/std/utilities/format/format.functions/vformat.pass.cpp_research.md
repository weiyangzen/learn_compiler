# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/vformat.pass.cpp

## Purpose
This runtime test validates non-locale `std::vformat` overloads for narrow and wide strings. It also includes a regression reproducer for a malformed unterminated runtime format string path.

## Important APIs/Data Structures
The central API is `std::vformat(fmt, std::make_format_args<context_t<CharT>>(args...))`. A small PR65011 reproducer calls `std::vformat_to` with a two-byte `std::string_view` containing `"{0"` to ensure exception handling is safe.

## Control Flow
The `test` lambda compares the formatted string with expected output. The `test_exception` lambda validates `std::format_error` and its message. `main` first runs the guarded regression reproducer when exceptions are enabled, then executes the full shared formatting corpus.

## Dependencies
The file includes `<format>`, assertions, containers, and libc++ assertion helpers. Shared helpers provide `format_tests`, `context_t`, and string literal adaptation.

## Integration Points
This test exercises the runtime format-string and type-erased argument path used by `vformat`. It complements checked `format` tests by covering errors that remain runtime-only for `string_view` format strings.

## Risks
The exception-message assertions are implementation-sensitive. The regression reproducer silently catches all exceptions, so its purpose is mainly to detect crashes or sanitizer findings rather than inspect output.

## Test/Build Signals
The file is C++20-only, disabled for a GCC always-inline issue, and `XFAIL`s when floating-point `to_chars` is missing. Runtime success is output equality plus expected `format_error` behavior.
