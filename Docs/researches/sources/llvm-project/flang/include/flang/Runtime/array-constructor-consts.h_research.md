# Research: sources/llvm-project/flang/include/flang/Runtime/array-constructor-consts.h

## Purpose
Defines the ABI support for building Fortran array constructors incrementally, treating the runtime helper as a vector-like push API that appends evaluated constructor values into descriptor-backed storage.

## Important APIs/Data Structures
- Forward declaration: `ArrayConstructorVector`.
- Size/alignment constants: `MaxArrayConstructorVectorSizeInBytes` and `MaxArrayConstructorVectorAlignInBytes`.
- Runtime APIs: `InitArrayConstructorVector`, `PushArrayConstructorValue`, and `PushArrayConstructorSimpleScalar`.
- Uses `Descriptor` for both the constructor storage and values being pushed.

## Control Flow
Lowering allocates storage large enough for an `ArrayConstructorVector`, initializes it with the destination descriptor and length-parameter policy, then pushes each evaluated constructor value. The runtime updates `nextValuePosition`, grows or allocates destination storage when needed, and copies scalar or array values into the rank-1 result.

## Dependencies
Includes `descriptor-consts.h` and `entry-names.h`. The documented behavior depends on descriptor allocation state, declared type information, extents, length type parameters, and source-location diagnostics.

## Integration Points
This API is used by lowering for array constructor expressions and may also be used when an array constructor feeds a suitable assignment left-hand side directly. It integrates with allocatable descriptor allocation, character length handling, and deep-copy restrictions for derived types.

## Risks
Length-parameter behavior depends on `useValueLengthParameters` and differs for character arrays, type-spec constructors, and direct LHS construction. Reallocation and overlap assumptions matter: the API assumes no overlapping constructor values when used against a variable destination. The max size/alignment constants are overapproximations and must stay large enough for every supported target.

## Test/Build Signals
Tests should cover empty and pre-sized constructors, scalar and array ac-values, character length mismatches, derived values requiring descriptors, simple scalar fast paths, and direct construction into assignment targets. Build signals include stable layout assumptions for `ArrayConstructorVector` across targets.
