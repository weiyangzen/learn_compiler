# Research: sources/gcc/libstdc++-v3/testsuite/27_io/headers/iosfwd/synopsis.cc

## Purpose
This file checks iosfwd forward declarations and typedef exposure. Depending on the directives, it either confirms the standard names are present in namespace `std` or that an unsupported mode produces the expected diagnostic.

## Important APIs/Data Structures
Key surfaced names in this file include `ios`, `wios`, `streambuf`, `istream`, `ostream`, `iostream`, `stringbuf`, `istringstream`, `ostringstream`, `stringstream`, `spanbuf`, `ispanstream`, and 56 more.
The include set shows the test boundary: `<iosfwd>`.

## Control Flow
This is a compile-only test with no runtime path. The build succeeds when the header declarations, type aliases, overload set, or conversion expression remain well-formed in this standard mode.

## Dependencies
Direct includes: `<iosfwd>` Wide-character support is conditionally relevant through `_GLIBCXX_USE_WCHAR_T` or explicit `wchar_t` coverage.

## Integration Points
DejaGNU directives set the execution mode: `dg-do compile `, `dg-require-normal-namespace "" `. The header synopsis checks integrate with the testsuite's normal-namespace mode, which expects the implementation to expose the standard names directly in `std`. Implementation feature macros influence the active branches: `_GLIBCXX_BEGIN_NAMESPACE_CXX11`, `_GLIBCXX_END_NAMESPACE_CXX11`, `_GLIBCXX_USE_CXX11_ABI`.

## Risks
Header synopsis tests are brittle when declarations move, when names are conditionally removed by language mode, or when implementation detail leaks change lookup behavior. Encoding and locale assumptions can make the result target-dependent even when the API surface is standard.

## Test/Build Signals
Test mode: compile; language mode: default testsuite mode. No libstdc++ helper harness header is needed beyond the standard include set, which signals a pure compile/synopsis check.
