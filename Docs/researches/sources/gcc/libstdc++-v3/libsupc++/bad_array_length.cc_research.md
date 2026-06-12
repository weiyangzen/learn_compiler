# Research: sources/gcc/libstdc++-v3/libsupc++/bad_array_length.cc

## Purpose
Defines `std::bad_array_length` locally for older language modes and wires `__cxa_throw_bad_array_length()` to throw it. This is the ABI bridge used when array bounds overflow before allocation.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_throw_bad_array_length. Visible dependencies include <new>. The main API surface is the exception class vtable entry points, especially the destructor and `what()` string returned to user code.

## Control Flow
This file defines the class members, then exposes `__cxa_throw_bad_array_length()` as a noreturn helper that immediately throws `std::bad_array_length` through the normal C++ throw path.

## Dependencies
Direct includes are <new>.

## Integration Points
These exception class members are reached from user code, RTTI helpers, and allocation/runtime failure paths that need a concrete thrown type with stable vtable definitions.

## Risks
Risk is low, but the returned strings and vtable anchors are ABI-visible. Removing the out-of-line definitions can affect symbol emission and linkage.

## Test/Build Signals
Build validation is mostly symbol-level: the vtable key functions and `what()` implementations must link correctly. Runtime tests can directly instantiate the exception type or trigger the corresponding runtime failure path and inspect `what()`.
