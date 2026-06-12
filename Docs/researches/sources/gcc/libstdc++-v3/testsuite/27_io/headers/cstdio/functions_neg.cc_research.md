# Research: sources/gcc/libstdc++-v3/testsuite/27_io/headers/cstdio/functions_neg.cc

## Purpose
This file checks C stdio header exposure. Depending on the directives, it either confirms the standard names are present in namespace `std` or that an unsupported mode produces the expected diagnostic.

## Important APIs/Data Structures
Key surfaced names in this file include `gets`.
The include set shows the test boundary: `<cstdio>`.

## Control Flow
Compilation is the control flow: the translation unit is intentionally compiled so that diagnostic directives match the marked lines. No runtime behavior is required.

## Dependencies
Direct includes: `<cstdio>`

## Integration Points
DejaGNU directives set the execution mode: `dg-do compile  { target c++14 `.

## Risks
Header synopsis tests are brittle when declarations move, when names are conditionally removed by language mode, or when implementation detail leaks change lookup behavior. Diagnostic matching can be fragile because compiler wording changes over time; the file uses `dg-error`, `dg-warning`, `dg-prune-output`, or `xfail` markers to absorb some variation.

## Test/Build Signals
Test mode: negative; language mode: C++14. No libstdc++ helper harness header is needed beyond the standard include set, which signals a pure compile/synopsis check.
