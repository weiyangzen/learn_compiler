# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/array-constructor.h

## Purpose

`array-constructor.h` defines the runtime state object used while constructing temporary arrays whose final extents or length parameters cannot be fully computed before execution.

## Important APIs/Data Structures

- `ArrayConstructorVector` holds the destination `Descriptor`, next insertion position, actual allocation size, source location, and a bit indicating whether value length parameters are used.
- `useValueLengthParameters()` exposes the private bit-field.
- Static assertions enforce ABI size and alignment limits from `array-constructor-consts.h`.

## Control Flow

The constructor captures references and counters supplied by caller code. Runtime array-constructor routines update `nextValuePosition` and allocation size while appending values to the descriptor-backed storage.

## Dependencies

It depends on `descriptor.h`, Flang runtime array-constructor constants, entry-name macros, and fixed-width integer types.

## Integration Points

Compiler-generated runtime calls can allocate this object in ABI-defined storage and pass it between array-constructor helper entry points. The embedded descriptor is the bridge to general runtime allocation and element addressing.

## Risks

The ABI size and alignment constraints are explicit; adding fields can break compiler/runtime compatibility. The destination descriptor is referenced, not owned, so lifetime must exceed the constructor operation.

## Test/Build Signals

Compilation should satisfy the static assertions. Runtime tests should cover constructors with deferred extents, character length parameters, and source-location diagnostics for allocation failures.
