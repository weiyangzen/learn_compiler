# Research: sources/llvm-project/libcxx/test/std/depr/depr.ios.members/streampos.pass.cpp

## Purpose
This runtime conformance test documents runtime libc++ conformance for deprecated iostream member aliases. It checks legacy `std::ios::streampos` compatibility against `std::ios_base` or stream typedef expectations using assertions, static assertions, small fixtures, and standard lit annotations.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<ios>`; `class ios_base`; `{`; `public:`; `typedef POS_T streampos;`; `};`.
- Important visible symbols/data structures include `std::ios`, `std::ios_base`, `ios_base`, `assert / NDEBUG behavior`.
- Representative checks include `(std::is_same<std::ios_base::streampos, std::streampos>::value), ""`.

## Control Flow
The flow consists of `main` that constructs fixtures/spans/streams and invokes the checks, assertion or static-assert checkpoints such as `(std::is_same<std::ios_base::streampos, std::streampos>::value), ""`.

## Dependencies
The file depends on standard/library headers `<ios>`, `<type_traits>` and local test support headers `"test_macros.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.ios.members`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
The deprecated aliases must remain ABI/source compatible where enabled, while still being hidden or diagnosed in modes that removed them.

## Test/Build Signals
Success means the test compiles, runs, and all runtime/compile-time checks pass. The source includes `static_assert` coverage. The source includes runtime `assert` coverage.
