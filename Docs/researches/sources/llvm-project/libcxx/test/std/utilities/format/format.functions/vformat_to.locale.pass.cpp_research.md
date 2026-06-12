# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/vformat_to.locale.pass.cpp

## Purpose
This runtime test validates locale-taking `std::vformat_to` overloads. It checks output through several iterator categories and validates runtime exception behavior.

## Important APIs/Data Structures
The file targets `std::vformat_to(out, std::locale(), fmt, std::make_format_args<context_t<CharT>>(args...))`. It tests output into pre-sized strings, `std::list`, `std::vector`, and fixed-size raw buffers.

## Control Flow
The `test` lambda runs four output paths and verifies returned iterators or resulting content. The `test_exception` lambda formats into a string through a back inserter and expects `std::format_error` with a specific message. `main` drives the common partial format corpus for supported character types.

## Dependencies
The file includes `<format>`, algorithms, assertions, lists, vectors, and helper headers for assertions, concatenated diagnostics, format tests, and string literals. It requires localization support.

## Integration Points
This test connects the type-erased `vformat_to` API to locale-aware formatting and output iterator behavior. It complements `vformat.locale.pass.cpp`, which returns strings directly.

## Risks
The raw buffer case assumes expected output is smaller than 4096 characters. Exception message checks may require maintenance if wording changes.

## Test/Build Signals
The test is C++20-only, unsupported without localization, disabled for a GCC always-inline issue, and `XFAIL`ed for missing floating-point `to_chars`. Assertions verify output, iterators, and exceptions.
