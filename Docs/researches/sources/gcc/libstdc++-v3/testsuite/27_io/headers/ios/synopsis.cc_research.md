# Research: sources/gcc/libstdc++-v3/testsuite/27_io/headers/ios/synopsis.cc

## Purpose
This file checks ios synopsis and typedef exposure. Depending on the directives, it either confirms the standard names are present in namespace `std` or that an unsupported mode produces the expected diagnostic.

## Important APIs/Data Structures
Key surfaced names in this file include `streamoff`, `streamsize`, `stateT`, `fpos`, `ios_base`, `charT`, `traits`, `basic_ios`.
The include set shows the test boundary: `<ios>`.

## Control Flow
This is a compile-only test with no runtime path. The build succeeds when the header declarations, type aliases, overload set, or conversion expression remain well-formed in this standard mode.

## Dependencies
Direct includes: `<ios>`

## Integration Points
DejaGNU directives set the execution mode: `dg-do compile `, `dg-require-normal-namespace "" `. The header synopsis checks integrate with the testsuite's normal-namespace mode, which expects the implementation to expose the standard names directly in `std`.

## Risks
Header synopsis tests are brittle when declarations move, when names are conditionally removed by language mode, or when implementation detail leaks change lookup behavior.

## Test/Build Signals
Test mode: compile; language mode: default testsuite mode. Notable anchors: 27.4.5, manipulators:; 27.4.5.2 adjustfield:; 27.4.5.3 basefield:; 27.4.5.4 floatfield:. No libstdc++ helper harness header is needed beyond the standard include set, which signals a pure compile/synopsis check.
