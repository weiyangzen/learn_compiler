# Research: sources/llvm-project/libcxx/src/iostream_init.h

## Purpose

`iostream_init.h` is a tiny implementation header included from `iostream.cpp` to define the static object that starts standard stream initialization. It marks the include as a system header so libc++ can use a reserved initialization priority without compiler diagnostics.

## Important APIs and Data Structures

- `#pragma GCC system_header` suppresses implementation-reserved `init_priority` diagnostics for this include context.
- `ios_base::Init __start_std_streams _LIBCPP_INIT_PRIORITY_MAX` is a hidden static object whose construction triggers standard stream initialization.

## Control Flow

When the translation unit is loaded, `__start_std_streams` is constructed at the maximum libc++ initialization priority. Its constructor calls `ios_base::Init::Init()` from `iostream.cpp`, which initializes the standard stream objects once.

## Dependencies

The header depends on being included inside namespace `std` after `ios_base::Init` and `_LIBCPP_HIDDEN` are declared. It also depends on `_LIBCPP_INIT_PRIORITY_MAX` from libc++ configuration.

## Integration Points

`iostream.cpp` includes this header after defining standard stream storage and before defining `DoIOSInit`. The object created here connects static initialization priority machinery to `ios_base::Init`, ensuring `cin`, `cout`, `cerr`, and `clog` are ready for user code.

## Risks

This header is context-sensitive: including it outside the intended namespace or without required macros and declarations will fail or define the initialization object incorrectly. Initialization-priority changes can affect whether standard streams are available before other static constructors use them.

## Test and Build Signals

Build signals include clean compilation without reserved init-priority warnings. Runtime signals include standard streams being initialized before user static constructors that include `<iostream>`, and no duplicate `__start_std_streams` definitions.
