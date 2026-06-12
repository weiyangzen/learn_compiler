# Research: sources/llvm-project/flang-rt/lib/runtime/array.h

## Purpose

`array.h` defines a small append-only dynamic array used inside the runtime where `std::vector` is avoided.

## Important APIs/Data Structures

`DynamicArray<T>` exposes destructor, `emplace_back(T &&)`, `reserve(std::size_t)`, `begin()`, and `end()`.

## Control Flow

Appending grows capacity from zero to four and then doubles it. `reserve()` allocates new storage with `AllocateMemoryOrCrash`, move-constructs existing elements, destroys old elements, frees old memory, and updates capacity. The destructor destroys live elements and frees storage.

## Dependencies

It depends on runtime memory allocation helpers and `Terminator` for crash-on-allocation-failure diagnostics.

## Integration Points

Runtime implementation files can use this container for simple append-only collections without depending on full STL allocation behavior.

## Risks

The container supports only move insertion and does not expose size/capacity APIs. It assumes moved-from elements can be destroyed safely and does not handle copy-only types. Iteration over null begin/end is valid only when consumers respect equality.

## Test/Build Signals

Build signals are template instantiation at use sites. Tests should cover growth, destructor calls, move-only element support, reserve no-op for smaller capacities, and allocation failure diagnostics where practical.
