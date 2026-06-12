# Research: sources/gcc/libstdc++-v3/libsupc++/bad_alloc.cc

## Purpose
Provides the out-of-line destructor and `what()` string for `std::bad_alloc`, giving the allocation runtime a stable exception type implementation in `libsupc++`.

## Important APIs/Data Structures
Key exported or locally significant symbols are bad_alloc::~bad_alloc. Visible dependencies include "new". The main API surface is the exception class vtable entry points, especially the destructor and `what()` string returned to user code.

## Control Flow
Control flow is trivial: the destructor is empty and `what()` returns a fixed string literal.

## Dependencies
Direct includes are "new".

## Integration Points
These exception class members are reached from user code, RTTI helpers, and allocation/runtime failure paths that need a concrete thrown type with stable vtable definitions.

## Risks
Risk is low, but the returned strings and vtable anchors are ABI-visible. Removing the out-of-line definitions can affect symbol emission and linkage.

## Test/Build Signals
Build validation is mostly symbol-level: the vtable key functions and `what()` implementations must link correctly. Runtime tests can directly instantiate the exception type or trigger the corresponding runtime failure path and inspect `what()`.
