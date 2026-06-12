# Research: sources/llvm-project/libcxx/include/__memory/inout_ptr.h

## Purpose
Implements C++23 `inout_ptr_t` and `inout_ptr` adapters for APIs that replace an existing smart pointer through an output pointer parameter.

## Important APIs/Data Structures
`inout_ptr_t<_Smart, _Pointer, _Args...>` stores a smart/raw pointer reference, constructor arguments, and a temporary pointer. The factory `inout_ptr<_Pointer = void>` deduces the pointer type.

## Control Flow
Construction captures the current pointer and releases or resets the smart pointer. Destruction writes the possibly updated pointer back by raw assignment, `reset`, or smart-pointer reconstruction, unless a non-raw smart pointer produced null. Conversion operators expose `_Pointer*` or `void**`.

## Dependencies
Uses memory forward declarations, `addressof`, pointer traits helpers, type traits, forwarding/move utilities, and `tuple`.

## Integration Points
Designed for C APIs with `T**` out parameters while preserving smart pointer ownership semantics.

## Risks
`shared_ptr` is explicitly unsupported. The adapter's destructor performs ownership transfer, so exceptions or incompatible constructors/reset signatures are critical.

## Test/Build Signals
Cover raw pointers, unique-like smart pointers, custom deleter arguments, null update behavior from LWG-3897, `void**` conversion, and C++23 gating.
