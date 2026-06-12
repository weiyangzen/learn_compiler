# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/avoid-endl.cpp

## Purpose
This file tests `performance-avoid-endl`, which warns on `std::endl` because it flushes streams and should usually be replaced by `'\n'`.

## Important APIs/Data Structures
The file mocks `std::basic_ostream`, `std::basic_iostream`, stream aliases and objects (`cout`, `wcout`, `cerr`, `wcerr`, `clog`, `wclog`), and the manipulator template `std::endl`. It also defines `CustomLogger` with stream-like `operator<<`.

## Control Flow
`good` contains newline-character and string-newline cases that should not warn. The bad sections cover stream insertion of `std::endl`, single manipulator insertion, multiple manipulators in one expression, direct function-call form `std::endl(stream)`, user stream variables, `using namespace std`, namespace aliases, custom stream-like loggers, and a macro-expanded `ENDL`.

## Dependencies
The RUN line invokes `%check_clang_tidy` with `performance-avoid-endl`. The standard streams are mocked locally; no real standard header is needed.

## Integration Points
The test integrates with overloaded operator recognition, manipulator function-call rewriting, namespace alias handling, unqualified lookup through `using namespace std`, custom stream type support, and macro diagnostic policy.

## Risks
The check must preserve expression chaining while replacing only the manipulator with `'\n'`. Direct-call forms require rewriting `std::endl(stream << expr)` to `(stream << expr) << '\n'` style output without changing evaluation order. Macro expansion should warn without unsafe macro edits.

## Test/Build Signals
`CHECK-MESSAGES` expect warnings on every `endl` use in bad sections. `CHECK-FIXES` verify conversion to `<< '\n'` for standard streams, user streams, namespace aliases, and direct function-call forms; the macro case is diagnostic-only.
