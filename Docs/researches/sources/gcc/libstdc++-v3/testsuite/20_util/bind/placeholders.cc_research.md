# Research: sources/gcc/libstdc++-v3/testsuite/20_util/bind/placeholders.cc

## Purpose
This file is a libstdc++ testsuite case for `std::bind` call wrappers, placeholders, cv/ref propagation, and regressions. It is scoped to the listed source only and exists to catch regressions in the library surface exercised here rather than to model the whole subsystem. Runtime verification is centered on `std::bind(std::minus<int>(), _1, _2)(five, seven) == -2` and `std::bind(std::minus<int>(), _2, _1)(five, seven) == 2`.

## Important APIs/Data Structures
- Primary library APIs: `std::placeholders`, `std::bind`, `std::minus`.
- Representative checks: `std::bind(std::minus<int>(), _1, _2)(five, seven) == -2`; `std::bind(std::minus<int>(), _2, _1)(five, seven) == 2`.

## Control Flow
The runtime path is explicit: `main` drives `test01`. Each helper performs fixed assertions and the test passes only if every `VERIFY` holds.

## Dependencies
- Headers pulled in directly: `functional`, `testsuite_hooks.h`.
- Testsuite helpers contribute assertion macros or custom helper types: `testsuite_hooks.h`.

## Integration Points
- dg directives tie the file into the libstdc++ harness: `dg-do run { target c++11 `.

## Risks
- As a fixed-input runtime test, it protects the enumerated cases in the file and can miss broader state combinations.

## Test/Build Signals
- Mode: `run { target c++11` under c++11.
- Raw signals seen in the file: 0 `static_assert`, 2 `VERIFY`, 0 expected diagnostic markers.
- Declared test entry points or helpers: `test01`, `main`.
- Build surface: `functional`, `testsuite_hooks.h`.
