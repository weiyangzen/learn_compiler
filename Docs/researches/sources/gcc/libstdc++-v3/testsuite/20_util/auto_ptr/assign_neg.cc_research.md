# Research: sources/gcc/libstdc++-v3/testsuite/20_util/auto_ptr/assign_neg.cc

## Purpose
This file is a libstdc++ testsuite case for legacy `std::auto_ptr` ownership and conversion behavior. It is scoped to the listed source only and exists to catch regressions in the library surface exercised here rather than to model the whole subsystem. The file relies on successful parsing or expected diagnostics more than on a large executable body.

## Important APIs/Data Structures
- Primary library APIs: `std::auto_ptr`.
- Local types or aliases shaping the scenario: `Base`, `Derived`.

## Control Flow
The runtime path is explicit: `main` drives `foo`, `test01`. Each helper performs fixed assertions and the test passes only if every `VERIFY` holds.

## Dependencies
- Headers pulled in directly: `memory`, `testsuite_hooks.h`.
- Testsuite helpers contribute assertion macros or custom helper types: `testsuite_hooks.h`.

## Integration Points
- dg directives tie the file into the libstdc++ harness: `dg-do compile `; `dg-add-options using-deprecated `; `dg-warning "auto_ptr. is deprecated" "" { target c++11 `.
- Expected-diagnostic matching is part of the contract: `auto_ptr. is deprecated`, `no match`.

## Risks
- Because the file is compile or preprocess oriented, it checks interface shape and diagnostics more than deep runtime behavior.
- Expected-warning and expected-error tests are sensitive to wording and standard-mode drift, so harness failures can come from diagnostic changes as well as semantic regressions.

## Test/Build Signals
- Mode: `compile` under c++11.
- Raw signals seen in the file: 0 `static_assert`, 0 `VERIFY`, 2 expected diagnostic markers.
- Declared test entry points or helpers: `foo`, `test01`, `main`.
- Build surface: `memory`, `testsuite_hooks.h`.
