# Research: sources/gcc/libstdc++-v3/testsuite/27_io/headers/fstream/synopsis.cc

## Purpose
This file checks fstream synopsis and typedef exposure. Depending on the directives, it either confirms the standard names are present in namespace `std` or that an unsupported mode produces the expected diagnostic.

## Important APIs/Data Structures
Key surfaced names in this file include `filebuf`, `wfilebuf`, `ifstream`, `wifstream`, `ofstream`, `wofstream`, `fstream`, `wfstream`, `charT`, `traits`, `basic_filebuf`, `basic_ifstream`, and 2 more.
The include set shows the test boundary: `<fstream>`.

## Control Flow
This is a compile-only test with no runtime path. The build succeeds when the header declarations, type aliases, overload set, or conversion expression remain well-formed in this standard mode.

## Dependencies
Direct includes: `<fstream>` Wide-character support is conditionally relevant through `_GLIBCXX_USE_WCHAR_T` or explicit `wchar_t` coverage.

## Integration Points
DejaGNU directives set the execution mode: `dg-do compile `, `dg-require-normal-namespace "" `. The header synopsis checks integrate with the testsuite's normal-namespace mode, which expects the implementation to expose the standard names directly in `std`.

## Risks
Header synopsis tests are brittle when declarations move, when names are conditionally removed by language mode, or when implementation detail leaks change lookup behavior. Encoding and locale assumptions can make the result target-dependent even when the API surface is standard.

## Test/Build Signals
Test mode: compile; language mode: default testsuite mode. No libstdc++ helper harness header is needed beyond the standard include set, which signals a pure compile/synopsis check.
