# Research: sources/llvm-project/libcxx/src/chrono_system_time_init.h

## Purpose
Provides the special static initialization declaration used by the Windows pre-Windows-8 `system_clock` fallback.

## Important APIs/Data Structures
Declares a `GetSystemTimeInit GetSystemTimeAsFileTimeFunc` object with maximum initialization priority.

## Control Flow
The including source wraps it as though inside a system header, allowing reserved init-priority use for implementation startup.

## Dependencies
Only meaningful when included from `chrono.cpp` after `GetSystemTimeInit` is defined and Windows fallback code is active. Notable gates/macros include `_LIBCPP_INIT_PRIORITY_MAX`.

## Integration Points
Lets `chrono.cpp` resolve `GetSystemTimePreciseAsFileTime` dynamically before `system_clock::now` uses it.

## Risks
This header is context-dependent and not standalone; moving it or changing initialization priority can break early clock calls.

## Test/Build Signals
Windows chrono builds and runtime clock tests cover it indirectly.
