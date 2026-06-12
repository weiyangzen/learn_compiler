# Research: sources/llvm-project/flang-rt/unittests/Runtime/TemporaryStack.cpp

## Purpose
This file tests runtime temporary stacks for descriptor values and descriptor metadata. It ensures pushed descriptors can be peeked and popped without losing descriptor fields, addenda, or pointed-to element data.

## Important APIs/data structures
The helper `descriptorAlmostEqual` compares descriptors except for data pointer identity while requiring identical pointed-to bytes. Runtime APIs include `CreateValueStack`, `PushValue`, `ValueAt`, `PopValue`, `DestroyValueStack`, `CreateDescriptorStack`, `PushDescriptor`, `DescriptorAt`, `PopDescriptor`, and `DestroyDescriptorStack`.

## Control flow
Basic tests push one descriptor, peek it, pop it, and compare. Multi-size tests generate 42 descriptors with varying rank, extent, and addendum presence, push all of them, verify random-access order with `ValueAt` or `DescriptorAt`, then pop in LIFO order and compare.

## Dependencies
Dependencies include runtime descriptor/tools/type-code headers, `flang/Common/ISO_Fortran_binding_wrapper.h`, allocation and C++ type helpers, `flang/Runtime/temporary-stack.h`, gtest, and `<vector>`.

## Integration points
Temporary stacks support generated runtime code that needs to save descriptor values or descriptor metadata across operations. These tests validate both deep value preservation and raw descriptor copying behavior.

## Risks
Descriptor addenda and variable rank sizes make stack storage error-prone. The value stack must copy array data, while the descriptor stack must preserve raw descriptor bytes including pointer-like fields. Miscomputed descriptor sizes can corrupt later entries.

## Test/build signals
Passing tests indicate temporary stack push/peek/pop behavior works for mixed descriptor sizes. Failures usually identify memory layout, copy-depth, addendum, or LIFO ordering bugs.
