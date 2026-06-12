# Research: sources/gcc/libstdc++-v3/testsuite/27_io/fpos/mbstate_t/4_neg.cc

## Purpose
This file checks how `std::fpos` and `std::streampos` preserve or expose `mbstate_t` state. The goal is to lock down ABI-sensitive state handling and conversions that historically regressed in libstdc++.

## Important APIs/Data Structures
Key surfaced names in this file include `translation-unit declarations in the included standard header`.
The include set shows the test boundary: `<ios>`.

## Control Flow
Compilation is the control flow: the translation unit is intentionally compiled so that diagnostic directives match the marked lines. Helper functions such as test04 provide the ill-formed expressions. No runtime behavior is required.

## Dependencies
Direct includes: `<ios>`

## Integration Points
DejaGNU directives set the execution mode: `dg-do compile `.

## Risks
`fpos` coverage is ABI-sensitive because state layout, integral conversions, iterator difference types, and `mbstate_t` representation can differ by target and library configuration. Diagnostic matching can be fragile because compiler wording changes over time; the file uses `dg-error`, `dg-warning`, `dg-prune-output`, or `xfail` markers to absorb some variation.

## Test/Build Signals
Test mode: negative; language mode: default testsuite mode. Notable anchors: 27.4.3 fpos. No libstdc++ helper harness header is needed beyond the standard include set, which signals a pure compile/synopsis check.
