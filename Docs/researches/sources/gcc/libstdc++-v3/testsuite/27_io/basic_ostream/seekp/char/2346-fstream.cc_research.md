# Research: sources/gcc/libstdc++-v3/testsuite/27_io/basic_ostream/seekp/char/2346-fstream.cc

## Purpose
This test exercises put-position seeking in libstdc++ and anchors the intent with the file-local note `27.6.2.4  basic_ostream seek members  [lib.ostream.seeks]`.

## Important APIs/Data Structures
Key APIs touched: `std::ios`, `VERIFY`, `std::abort`, `std::fstream`, `std::ios::beg`, `std::ios::in`, `std::ios::out`, `std::iostream`, `std::streampos`.

## Control Flow
`main()` invokes `test02()` in sequence. Each scenario builds a small fixture, calls the target API, and validates state, return values, or produced text with `VERIFY`.

## Dependencies
Direct headers: `<ostream>`, `<istream>`, `<fstream>`, `<cstdlib>`, `<testsuite_hooks.h>`. DejaGnu directives shape how the test is built or run: `dg-require-fileio "" `. The libstdc++ testsuite harness contributes `VERIFY` via `testsuite_hooks.h`.

## Integration Points
Within the `27_io` testsuite, this file adds coverage for `put-position seeking`. It links the public stream facade to lower-level buffer pointers, locale state, or error bits that are observable through the API under test.

## Risks
The test targets a narrow contract slice, so nearby behaviors not asserted here can still regress unnoticed.

## Test/Build Signals
The harness must provide file I/O support. Runtime success is expressed through `VERIFY` assertions.
