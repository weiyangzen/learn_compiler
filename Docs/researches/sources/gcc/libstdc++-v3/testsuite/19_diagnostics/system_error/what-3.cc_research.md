# Research: sources/gcc/libstdc++-v3/testsuite/19_diagnostics/system_error/what-3.cc

## Purpose
This file is a libstdc++ testsuite case for `std::system_error::what()` message composition and storage. It is scoped to the listed source only and exists to catch regressions in the library surface exercised here rather than to model the whole subsystem. Runtime verification is centered on `std::string(obj1.what()).find(strlit1) != std::string::npos` and `std::string(obj1.what()).find(strlit2) != std::string::npos`.

## Important APIs/Data Structures
- Primary library APIs: `std::string`, `std::system_error`, `std::error_code`, `std::string::npos`.
- Representative checks: `std::string(obj1.what()).find(strlit1) != std::string::npos`; `std::string(obj1.what()).find(strlit2) != std::string::npos`.

## Control Flow
The runtime path is explicit: `main` drives `allocate_on_stack`, `test04`. Each helper performs fixed assertions and the test passes only if every `VERIFY` holds.

## Dependencies
- Headers pulled in directly: `string`, `system_error`, `testsuite_hooks.h`.
- Testsuite helpers contribute assertion macros or custom helper types: `testsuite_hooks.h`.

## Integration Points
- dg directives tie the file into the libstdc++ harness: `dg-do run { target c++11 `.

## Risks
- As a fixed-input runtime test, it protects the enumerated cases in the file and can miss broader state combinations.

## Test/Build Signals
- Mode: `run { target c++11` under c++11.
- Raw signals seen in the file: 0 `static_assert`, 2 `VERIFY`, 0 expected diagnostic markers.
- Declared test entry points or helpers: `allocate_on_stack`, `test04`, `main`.
- Build surface: `string`, `system_error`, `testsuite_hooks.h`.
