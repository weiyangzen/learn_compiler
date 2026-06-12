# Research: sources/llvm-project/flang-rt/unittests/Runtime/Support.cpp

## Purpose
This file tests miscellaneous descriptor support routines: descriptor copying with modified attributes/lower bounds, assumed-size detection, descriptor byte sizing, and contiguity queries.

## Important APIs/data structures
The tests use `MakeArray`, `Descriptor`, `StaticDescriptor`, `CFI_section`, and runtime APIs `RTNAME(CopyAndUpdateDescriptor)`, `RTNAME(IsAssumedSize)`, `RTNAME(IsContiguous)`, and `RTNAME(IsContiguousUpTo)`. `LowerBoundModifier` drives copied lower-bound policy.

## Control flow
The copy test builds an array descriptor, changes lower bounds, copies it three times with different attributes and lower-bound modifiers, and validates the result metadata. Other tests mutate extents, iterate type categories for byte sizing, and create a strided CFI section to test contiguity.

## Dependencies
Dependencies include `flang/Runtime/support.h`, descriptor headers, `tools.h`, and gtest.

## Integration points
These support APIs are shared by runtime intrinsic and lowering support code that manipulates descriptors. The tests validate metadata-only operations that many higher-level runtime entry points rely on.

## Risks
Descriptor copies can accidentally alter base addresses, attributes, or bounds. Assumed-size detection depends on negative extent convention. Partial contiguity requires correct stride interpretation across dimensions.

## Test/build signals
Passing tests indicate descriptor support helpers preserve or rewrite metadata as intended. Failures point to foundational descriptor behavior likely to affect many intrinsics.
