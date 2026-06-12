# Research: sources/llvm-project/libcxx/include/__new/placement_new_delete.h

## Purpose

Defines standard placement new and matching placement delete overloads for constructing objects at caller-supplied addresses.

## Important APIs/data structures

Provides inline `operator new(size_t, void*)`, `operator new[](size_t, void*)`, and no-op placement delete counterparts. C++26 constexpr support is applied by feature macros.

## Control flow

Placement new returns the provided pointer unchanged. Placement delete does nothing and exists only as a matching deallocation function if construction throws.

## Dependencies

Depends on `size_t` and libc++ configuration macros.

## Integration points

Used by raw-storage construction throughout libc++ and exposed through `<new>` for user placement construction.

## Risks

These overloads must remain inline, trivial, and non-allocating. Any null checking or allocation behavior would violate standard placement-new semantics and break low-level construction utilities.

## Test/build signals

Build signals include placement-new construction tests and constexpr availability checks in C++26 modes. Runtime signals are identity return of the supplied address and no-op delete behavior.
