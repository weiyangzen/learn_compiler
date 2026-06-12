# Research: sources/llvm-project/libcxx/src/std_stream.h

## Purpose
Provides hidden `basic_streambuf` implementations that connect libc++ standard streams to C `FILE*` streams with locale conversion.

## Important APIs/Data Structures
Defines `std::__stdinbuf<_CharT>` and `std::__stdoutbuf<_CharT>`. They store `FILE*`, `codecvt` facets, conversion state, encoding flags, cached putback state, and Windows wide-character special cases.

## Control Flow
Input routes `underflow` and `uflow` through `__getchar`, using no-conversion reads or incremental `codecvt::in` conversion with rollback. `pbackfail` restores consumed characters. Output converts through `codecvt::out`, writes no-conversion data directly, and flushes shift state in `sync`.

## Dependencies
Uses libc++ locale/config headers, `<cstdio>`, `<istream>`, `<ostream>`, macro hygiene, and wide C I/O when enabled.

## Integration Points
Used by standard stream initialization for narrow and wide `cin`, `cout`, `cerr`, and related stream objects.

## Risks
Risks include partial multibyte conversion state, putback after conversion, unsupported encodings above the fixed buffer limit, and Windows wide `FILE*` mode differences.

## Test/Build Signals
Signals include iostream locale-imbue tests, wide/narrow stdio tests, putback/unget behavior, EOF handling, flush/unshift behavior, and Windows stream mode coverage.
