# Research: sources/llvm-project/libcxx/test/std/namespace/addressable_functions.sh.cpp

## Purpose
Verifies standard I/O manipulators specified as addressable have stable function addresses across translation units.

## Important APIs/Data Structures
- Format flag manipulators such as `std::boolalpha`, `std::hex`, `std::fixed`, and `std::defaultfloat`.
- `std::endl`, `std::ends`, `std::flush`, and `std::ws` for `char` and conditional `wchar_t` streams.

## Control Flow
- The lit script compiles the same source twice with `TU1` and `TU2`, links them, and runs the TU2 `main`.
- Each TU builds maps from names to function pointers; `main` asserts pointers from both TUs are identical for every listed manipulator.

## Dependencies
- Depends on `<cassert>`, `<ios>`, `<istream>`, `<ostream>`, `<map>`, `<string>`, `<utility>`, and `test_macros.h`.

## Integration Points
- Covers namespace-level ABI/linkage behavior for standard library functions, not just callable behavior.

## Risks
- Inline wrapper or hidden-visibility changes can create per-TU addresses even when calls still work.

## Test/Build Signals
- Lit/build directives in the file: RUN: %{cxx} %{flags} %{compile_flags} -c %s -o %t.tu1.o -DTU1; RUN: %{cxx} %{flags} %{compile_flags} -c %s -o %t.tu2.o -DTU2; RUN: %{cxx} %t.tu1.o %t.tu2.o %{flags} %{link_flags} -o %t.exe; RUN: %{exec} %t.exe; UNSUPPORTED: no-localization.
- Primary compile dependencies/imports: <cassert>, <ios>, <istream>, <map>, <ostream>, <string>, <utility>, "test_macros.h".
- The explicit `RUN` lines compile, link, and execute a two-translation-unit test.
