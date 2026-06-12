# Research: sources/llvm-project/flang/lib/Evaluate/initial-image.cpp

## Purpose
`initial-image.cpp` implements the non-template parts of `InitialImage`, the byte-image representation used while processing Fortran `DATA` initialization and converting storage images back into constant initializer expressions.

## Important APIs and Data Structures
- `InitialImage::Add(offset, bytes, const Constant<SomeDerived>&, FoldingContext&)` writes derived-type constants into the image component by component.
- `InitialImage::AddPointer(offset, const Expr<SomeType>&)` records pointer initializers separately from raw bytes.
- `InitialImage::Incorporate(...)` copies bytes from another image for EQUIVALENCE-style composition.
- `InitialImage::AsConstant(...)` reconstructs a typed `Expr<SomeType>` from bytes and pointer entries.
- `InitialImage::AsConstantPointer(offset)` retrieves a pointer initializer by byte offset.
- `AsConstantHelper` is the `common::SearchTypes()` visitor that instantiates the correct `Constant<T>` type for reconstruction.

## Control Flow
Derived constant insertion first validates range and element counts, computes per-element byte size, walks elements using the constant's lower bounds and subscript incrementer, and then writes each component. Pointer components go into the pointer map, allocatable or automatic components reject the image as non-constant, and ordinary components recurse through `Add()`.

`Incorporate()` asserts valid ranges and that the source has no pointer entries, then performs a byte comparison/copy and returns whether anything changed. Reconstruction via `AsConstantHelper::Test<T>()` filters candidate types by dynamic category and kind, allocates a typed vector of elements, computes stride from `DynamicType::MeasureSizeInBytes()`, and then reconstructs derived, character, or lengthless intrinsic constants. Derived reconstruction recursively processes components, injecting `NULL()` for absent pointer or allocatable values where lowering expects explicit nulls.

## Dependencies
- `flang/Evaluate/initial-image.h` supplies template `Add()` overloads, result codes, raw byte storage, and the pointer map.
- Semantics scope and tools are used to iterate derived-type components and query pointer, procedure pointer, allocatable, automatic, and object-entity properties.
- Evaluate helpers provide `DynamicType`, `Constant`, `Expr`, `TotalElementCount`, `GetConstantExtents`, `AsGenericExpr`, and folding context size queries.
- `<cstring>` supplies byte comparisons and copies.

## Integration Points
- DATA statement processing uses `InitialImage` to collect initialized storage for symbols before creating constants.
- Derived-type layout depends on semantic component offsets and sizes computed elsewhere.
- EQUIVALENCE initialization can merge byte images with `Incorporate()`, but pointer entries are explicitly disallowed in that path.
- Lowering benefits from explicit `NULL()` entries for allocatable and pointer components when no pointer initializer exists.

## Risks
- Endianness is marked TODO in byte-to-scalar and scalar-to-byte paths, so cross-endian host/target folding is a known risk.
- Component offset/size mismatches lead to `SizeMismatch`; correctness depends on semantic layout data being finalized and target-aware.
- Character handling pads with blanks on insertion but can pad with zero on reconstruction when requested; wrong length or byte stride can produce subtle initializer changes.
- Pointer images are separate from raw bytes, so any merge or copy path must preserve the invariant that pointer-bearing images are not incorporated as plain bytes.

## Test and Build Signals
- Built into the `FortranEvaluate` library.
- Useful tests include DATA initialization of intrinsic arrays, character data with padding, derived-type constants with nested components, pointer and allocatable components, EQUIVALENCE image incorporation, and out-of-range or size-mismatch diagnostics.
- The header-level template overloads and this implementation should be validated together because raw byte insertion and typed reconstruction are complementary paths.
