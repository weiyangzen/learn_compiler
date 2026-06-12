# Research: sources/gcc/libstdc++-v3/testsuite/20_util/allocator/void.cc

## Purpose
This file is a libstdc++ testsuite case for `std::allocator` behavior, typedefs, and regression coverage. It is scoped to the listed source only and exists to catch regressions in the library surface exercised here rather than to model the whole subsystem. The strongest compile-time checks include `std::allocator<void>::propagate_on_container_move_assignment(), "POCMA trait should always be present"` and `std::allocator<void>::is_always_equal(), "is_always_equal trait should be present before C++26"`.

## Important APIs/Data Structures
- Primary library APIs: `std::allocator`, `std::allocator_traits`, `std::is_same`, `std::size_t`, `std::ptrdiff_t`, `std::is_trivially_default_constructible`.
- Local types or aliases shaping the scenario: `alloc_type`.
- Representative checks: `std::allocator<void>::propagate_on_container_move_assignment(), "POCMA trait should always be present"`; `std::allocator<void>::is_always_equal(), "is_always_equal trait should be present before C++26"`.

## Control Flow
The runtime path is explicit: `main` drives `test01`. Each helper performs fixed assertions and the test passes only if every `VERIFY` holds.

## Dependencies
- Headers pulled in directly: `memory`, `testsuite_hooks.h`.
- Testsuite helpers contribute assertion macros or custom helper types: `testsuite_hooks.h`.

## Integration Points
- dg directives tie the file into the libstdc++ harness: `dg-do run { target c++11 `; `dg-require-effective-target hosted `.

## Risks
- As a fixed-input runtime test, it protects the enumerated cases in the file and can miss broader state combinations.
- Part of the coverage is environment-sensitive because target capabilities, ABI mode, or special compiler options gate the scenario.

## Test/Build Signals
- Mode: `run { target c++11` under c++11.
- Raw signals seen in the file: 13 `static_assert`, 1 `VERIFY`, 0 expected diagnostic markers.
- Declared test entry points or helpers: `test01`, `main`.
- Build surface: `memory`, `testsuite_hooks.h`.
