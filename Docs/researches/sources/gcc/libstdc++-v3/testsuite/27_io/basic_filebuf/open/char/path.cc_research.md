# Research: sources/gcc/libstdc++-v3/testsuite/27_io/basic_filebuf/open/char/path.cc

## Purpose
This file is a libstdc++ testsuite case for open/close semantics and mode handling for `basic_filebuf`. It exercises `open/char/path.cc` in a narrowly-scoped regression or mode-matrix scenario. It specifically checks the C++17 `std::filesystem::path` overload against the legacy `const char*` overload. File-local fixtures/constants such as `filename` drive the scenario.

## Important APIs/Data Structures
Primary APIs are `open`, `is_open`. Data structures/helpers include the concrete `std::basic_filebuf`/`std::filebuf` specialization under test.

## Control Flow
`main` dispatches to `test01`, which walks through `open`, `is_open`. Assertions then pin the expected state transitions, including `fb.is_open()`.

## Dependencies
The file depends on headers `fstream`, `filesystem`, `testsuite_hooks.h`, testsuite fixtures `filebuf_members-1.tst`, the filesystem TS/runtime library support.

## Integration Points
Integration points are `VERIFY`-based testsuite assertions, the `std::filesystem::path` overload set.

## Risks
Key risks covered: the expected fixture bytes must match the assumptions hard-coded in the `VERIFY` checks.

## Test/Build Signals
## Test/build signals
`dg-*` directives: `dg-options "-lstdc++fs" `; `dg-do run { target c++17 `; `dg-require-fileio "" `; `dg-require-filesystem-ts "" `; `dg-additional-files "filebuf_members-1.tst" `. `VERIFY` count: 1. runtime signal is process exit after the assertions in `main`/test helpers.
