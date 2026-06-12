# Research: sources/gcc/libstdc++-v3/libsupc++/bad_typeid.cc

## Purpose
Provides the concrete `std::bad_typeid` implementation used when `typeid(*p)` is applied to a null polymorphic pointer.

## Important APIs/Data Structures
Key exported or locally significant symbols are none. Visible dependencies include <typeinfo>. The main API surface is the exception class vtable entry points, especially the destructor and `what()` string returned to user code.

## Control Flow
The destructor is empty and `what()` returns the constant diagnostic string used by null-polymorphic `typeid` failures.

## Dependencies
Direct includes are <typeinfo>.

## Integration Points
These exception class members are reached from user code, RTTI helpers, and allocation/runtime failure paths that need a concrete thrown type with stable vtable definitions.

## Risks
Risk is low, but the returned strings and vtable anchors are ABI-visible. Removing the out-of-line definitions can affect symbol emission and linkage.

## Test/Build Signals
Build validation is mostly symbol-level: the vtable key functions and `what()` implementations must link correctly. Runtime tests can directly instantiate the exception type or trigger the corresponding runtime failure path and inspect `what()`.
