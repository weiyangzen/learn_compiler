# Research: sources/llvm-project/flang-rt/lib/runtime/array-constructor.cpp

## Purpose

`array-constructor.cpp` implements runtime support for array constructor temporaries whose final extent or length parameters may not be known at compile time.

## Important APIs/Data Structures

Important APIs include `InitArrayConstructorVector`, `PushArrayConstructorValue`, `PushArrayConstructorSimpleScalar`, and internal helpers `initialAllocationSize` and `AllocateOrReallocateVectorIfNeeded`.

## Control Flow

Initialization placement-news an `ArrayConstructorVector`. Each push determines source element count, adopts first-value length parameters when needed, allocates or grows a rank-one allocatable result, establishes a pointer section for the destination slice, and copies values via `AssignTemporary` or raw `memcpy` for simple scalars.

## Dependencies

It depends on array-constructor declarations, derived runtime, descriptors, terminator/tools, type-info, allocatable allocation, and assignment APIs.

## Integration Points

Lowered array constructors call these entries when constructor values are produced incrementally or length parameters are determined from values.

## Risks

Reallocation uses raw memory growth and descriptor extent changes, so existing elements must remain valid. Character length mismatches without type-spec crash. Polymorphic source dynamic type is intentionally not inherited for no-type-spec constructors.

## Test/Build Signals

Build signals are exported constructor vector symbols. Tests should cover precomputed and growing extents, first-value LEN adoption, character length mismatch diagnostics, scalar and array pushes, zero-sized values, and reallocation growth behavior.
