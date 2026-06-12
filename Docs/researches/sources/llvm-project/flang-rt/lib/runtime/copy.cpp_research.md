# Research: sources/llvm-project/flang-rt/lib/runtime/copy.cpp

## Purpose
Implements type-aware element copying into uninitialized storage, including deep duplication of allocatable and automatic components in derived types.

## Important APIs/data structures
Exports `CopyElement(const Descriptor &to, const SubscriptValue toAt[], const Descriptor &from, const SubscriptValue fromAt[], Terminator &)`. Internal helpers include `CopyDescriptor`, `StaticDescriptorsPair`, `Stack<CopyDescriptor>`, and `Stack<StaticDescriptorsPair>`. It relies on `Descriptor`, `DescriptorAddendum`, and `typeInfo::Component` metadata.

## Control flow
For non-derived elements, it performs a checked byte-for-byte copy. For derived elements, it uses an explicit stack instead of recursion. Each stack item copies the current element bytes, then scans components. Allocatable/automatic component descriptors are allocated and pushed for deep copy. Nested nonallocatable derived data components get temporary static descriptors pushed on a separate stack and are then processed.

## Dependencies
Uses `copy.h`, `stack.h`, descriptor and type-info headers, `terminator.h`, `flang/Runtime/allocatable.h`, and runtime memory helpers.

## Integration points
Used where the runtime must duplicate values into fresh storage without invoking full assignment semantics, especially for derived-type components and temporary construction. It complements assignment logic but has a narrower “uninitialized destination” contract.

## Risks
The function assumes matching element sizes and compatible derived metadata. Descriptor stack lifetimes must remain aligned with copy-stack entries. It copies parent element bytes before deep-copying components, so component descriptors must be sanitized and reallocated correctly to avoid aliasing source allocatables.

## Test/build signals
Tests should cover derived values with nested allocatable, automatic, and derived data components; zero-sized components; arrays of derived type; and simple intrinsic fast path. No local build or test was run for this research note.
