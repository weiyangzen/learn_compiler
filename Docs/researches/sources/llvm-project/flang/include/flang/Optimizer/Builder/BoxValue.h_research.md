# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/BoxValue.h

## Purpose
`BoxValue.h` defines internal extended-value containers used by lowering and FIR builders to carry an entity’s base value plus dynamic Fortran metadata such as character length, shape, lower bounds, descriptor boxes, type parameters, and mutable allocation state.

## Important APIs/Data Structures
- `AbstractBox`, `CharBoxValue`, `PolymorphicValue`, `AbstractArrayBox`, `ArrayBoxValue`, `CharArrayBoxValue`, `ProcBoxValue`, `BoxValue`, and `MutableBoxValue` model specific value categories.
- `MutableProperties` stores descriptor properties in variables when safe.
- `ExtendedValue` is the top-level variant over unboxed, character, array, procedure, box, mutable, and polymorphic values.
- Utility functions include `getBase`, `getLen`, `substBase`, `isArray`, `getTypeParams`, `getBaseTypeOf`, and `getElementTypeOf`.
- `factory` helpers recover type parameters and extents, sometimes generating IR.

## Control Flow
Constructors validate invariants, such as keeping `fir.boxchar` out of `CharBoxValue` and unboxed character buffers out of `ExtendedValue`. Query methods unwrap FIR reference/box/sequence types to derive rank, element type, memory type, polymorphism, and assumed-rank state. `ExtendedValue` dispatches through the matcher variant to compute rank and polymorphism.

## Dependencies
The header depends on FIR types, fatal-error support, matcher utilities, MLIR values/operation support, LLVM small vectors/raw streams, and FIR builder/array-load declarations.

## Integration Points
`SymMap`, expression lowering, character lowering, intrinsic lowering, array lowering, and directive operand gathering all traffic in `ExtendedValue` or its contained box types. The factory helpers are central for recovering runtime shape and type metadata from descriptors.

## Risks
Misplacing values into the wrong category can lose character lengths, array bounds, polymorphic source boxes, or mutable descriptor state. `MutableBoxValue` requires a memory reference to a box of heap/pointer type. Some shape fields are explicit-only and not guaranteed to match descriptor runtime shape.

## Test/Build Signals
Tests should cover scalar, character, arrays with lower bounds, char arrays, procedure pointers with host context, polymorphic values, assumed-rank boxes, allocatable/pointer mutable boxes, descriptor-derived extents, and type parameter recovery.
