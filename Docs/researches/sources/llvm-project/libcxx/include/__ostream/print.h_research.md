# Research: sources/llvm-project/libcxx/include/__ostream/print.h

## Purpose
Implements C++23 ostream overloads for `std::print`, `std::println`, `std::vprint_nonunicode`, and, when enabled, `std::vprint_unicode`. It bridges formatted output with `ostream` sentry/state semantics and platform Unicode terminal handling.

## Important APIs/Data Structures
The main helpers are `__vprint_nonunicode`, `vprint_nonunicode`, `__vprint_unicode`, `vprint_unicode`, `print`, `println`, and the exported ABI hook `__get_ostream_file(ostream&)`. Output is materialized as `string` from `vformat` and written through the stream buffer or native print path.

## Control Flow
Non-Unicode printing constructs an `ostream::sentry`, formats using the stream locale, appends a newline when requested, then calls `sputn`; short writes set `badbit | failbit`. Unicode printing falls back to non-Unicode except on Windows terminal streams, where it flushes, formats without locale, and calls the native Unicode output helper.

## Dependencies
Depends on `<format>`, `<print>`, `<ios>`, `<streambuf>`, `basic_ostream`, and feature macros for localization, C++23, Unicode, exceptions, and Windows API.

## Integration Points
This header is consumed by public ostream printing overloads and by the print implementation's terminal detection/output helpers.

## Risks
Behavior is highly feature-macro dependent. The Windows Unicode path uses a dylib ABI hook and different locale behavior than the non-Unicode path. Formatting exceptions intentionally propagate differently from output exceptions.

## Test/Build Signals
Requires localization and C++23. Build coverage should exercise Unicode enabled/disabled, Windows terminal detection, streambuf short writes, exception masks, and `println(os)` newline behavior.
