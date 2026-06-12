# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/path/query/empty_neg.cc

## Purpose
This file validates `std::filesystem::path` path predicate queries. It checks that the library accepts the intended inputs and produces the expected normalized, compared, queried, or converted path form.

## Important APIs/Data Structures
Key surfaced names in this file include `empty`.
The include set shows the test boundary: `<filesystem>`.

## Control Flow
Compilation is the control flow: the translation unit is intentionally compiled so that diagnostic directives match the marked lines. Helper functions such as test01 provide the ill-formed expressions. No runtime behavior is required.

## Dependencies
Direct includes: `<filesystem>`

## Integration Points
DejaGNU directives set the execution mode: `dg-do compile { target c++17 `.

## Risks
Path semantics are platform-sensitive: native separators, root-name parsing, locale/encoding conversion, and `char8_t` support can all change observable results. Diagnostic matching can be fragile because compiler wording changes over time; the file uses `dg-error`, `dg-warning`, `dg-prune-output`, or `xfail` markers to absorb some variation.

## Test/Build Signals
Test mode: negative; language mode: C++17. No libstdc++ helper harness header is needed beyond the standard include set, which signals a pure compile/synopsis check.
