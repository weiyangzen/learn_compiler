# Research: sources/gcc/libstdc++-v3/testsuite/20_util/any/cons/nontrivial.cc

## Purpose
This file is a libstdc++ testsuite case for `std::any` storage, casting, construction, and modifier semantics. It is scoped to the listed source only and exists to catch regressions in the library surface exercised here rather than to model the whole subsystem. The strongest compile-time checks include `std::is_nothrow_move_constructible<LocationAware>::value,` and `!std::is_trivially_copyable<LocationAware>::value,`.

## Important APIs/Data Structures
- Primary library APIs: `std::is_nothrow_move_constructible`, `std::is_trivially_copyable`, `std::any`, `std::move`.
- Local types or aliases shaping the scenario: `LocationAware`.
- Representative checks: `std::is_nothrow_move_constructible<LocationAware>::value,`; `!std::is_trivially_copyable<LocationAware>::value,`.

## Control Flow
The runtime path is explicit: `main` drives `test01`, `test02`, `test03`. Each helper performs fixed assertions and the test passes only if every `VERIFY` holds.

## Dependencies
- Headers pulled in directly: `any`, `testsuite_hooks.h`.
- Testsuite helpers contribute assertion macros or custom helper types: `testsuite_hooks.h`.

## Integration Points
- dg directives tie the file into the libstdc++ harness: `dg-do run { target c++17 `.

## Risks
- As a fixed-input runtime test, it protects the enumerated cases in the file and can miss broader state combinations.

## Test/Build Signals
- Mode: `run { target c++17` under c++17.
- Raw signals seen in the file: 2 `static_assert`, 1 `VERIFY`, 0 expected diagnostic markers.
- Declared test entry points or helpers: `test01`, `test02`, `test03`, `main`.
- Build surface: `any`, `testsuite_hooks.h`.
