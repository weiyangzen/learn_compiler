# Research: sources/gcc/libstdc++-v3/testsuite/20_util/bad_function_call/what.cc

## Purpose
This file is a libstdc++ testsuite case for `std::bad_function_call` exception behavior. It is scoped to the listed source only and exists to catch regressions in the library surface exercised here rather than to model the whole subsystem. Runtime verification is centered on `e.what() == std::string("bad_function_call")`.

## Important APIs/Data Structures
- Primary library APIs: `std::function`, `std::exception`, `std::string`.
- Representative checks: `e.what() == std::string("bad_function_call")`.

## Control Flow
The file executes directly through `main`, with success defined by embedded assertions and by avoiding unexpected exceptions.

## Dependencies
- Headers pulled in directly: `functional`, `string`, `testsuite_hooks.h`.
- Testsuite helpers contribute assertion macros or custom helper types: `testsuite_hooks.h`.

## Integration Points
- dg directives tie the file into the libstdc++ harness: `dg-do run { target c++11 `.

## Risks
- As a fixed-input runtime test, it protects the enumerated cases in the file and can miss broader state combinations.

## Test/Build Signals
- Mode: `run { target c++11` under c++11.
- Raw signals seen in the file: 0 `static_assert`, 1 `VERIFY`, 0 expected diagnostic markers.
- Declared test entry points or helpers: `main`.
- Build surface: `functional`, `string`, `testsuite_hooks.h`.
