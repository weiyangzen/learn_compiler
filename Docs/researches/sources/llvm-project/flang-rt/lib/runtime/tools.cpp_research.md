# Research: sources/llvm-project/flang-rt/lib/runtime/tools.cpp

## Purpose

`tools.cpp` implements shared utility functions for character handling, descriptor validation, descriptor copying, environment-style descriptor stores, and partial-reduction result allocation. These helpers are used across many Flang runtime subsystems.

## Important APIs/Data Structures

- Character helpers: `TrimTrailingSpaces`, `SaveDefaultCharacter`, `IdentifyValue`, `ToFortranDefaultCharacter`, and `EnsureNullTerminated`.
- Descriptor checks: `CheckConformability`, `CheckIntegerKind`, `IsValidCharDescriptor`, and `IsValidIntDescriptor`.
- Copy helpers: `ShallowCopy` plus rank/type-specialized internal copy templates for contiguous and discontiguous descriptors.
- Descriptor stores: `CopyCharsToDescriptor` and `StoreIntToDescriptor`.
- `FitsInIntegerKind` and `CreatePartialReductionResult` support intrinsic result allocation and validation.

## Control Flow

Character option matching uppercases lowercase ASCII input and ignores trailing blanks when matching against a null-terminated possibilities table. Fortran string output copies or truncates C strings and blank-pads fixed-length destinations.

`CheckConformability` accepts scalar `x` as conforming to any target, otherwise checks equal rank and equal extents. Diagnostics include argument names and dimension extents.

`ShallowCopy` selects optimized copy paths based on contiguity, rank, type category, and element size. Contiguous-to-contiguous copies use one bulk `memcpy`; discontiguous paths iterate descriptor subscripts. Rank specialization tries common ranks from one through `maxRank`.

`CreatePartialReductionResult` validates `DIM`, builds the result shape by removing that dimension, establishes an allocatable descriptor with one-based bounds, and allocates storage.

## Dependencies

- `flang-rt/runtime/tools.h` declares the helpers and supporting templates.
- `Descriptor`, `DescriptorIterator`, `Dimension`, `TypeCode`, and `SubscriptValue` drive descriptor operations.
- `Terminator`, `Stat*` helpers, memory allocation helpers, and runtime `mem*` wrappers provide diagnostics and low-level operations.
- `<algorithm>`, `<cstdint>`, `<cstdlib>`, and `<cstring>` support utility logic.

## Integration Points

- Transformational intrinsics, reductions, environment intrinsics, and assignment paths use these shared helpers.
- `CreatePartialReductionResult` is the common allocation routine for `DIM=` reductions in files such as `sum.cpp` and `reduction.cpp`.
- `ShallowCopy` is exposed both as a general utility and via transformational runtime entry points.
- Descriptor validation helpers enforce runtime ABI contracts for optional Fortran arguments.

## Risks

- `ShallowCopy` is shallow: derived-type components, allocatables, or pointers are copied by bytes/descriptors rather than deep semantic assignment.
- `CopyCharsToDescriptor` assumes `offset <= ElementBytes`; larger offsets return `StatValueTooShort` but depend on signed conversion logic.
- `CheckIntegerKind` accepts only power-of-two kinds from 1 through 16; new nonstandard kinds need updates.
- Optimized typed copy paths assume descriptor type and element byte size accurately describe the memory.

## Test/Build Signals

- Tests should cover contiguous/discontiguous copy combinations, rank-specialized and fallback paths, integer/real/character/derived descriptors, and scalar conformability.
- Character tests should include mixed case, trailing blanks, truncation, blank padding, null termination, and null input.
- Partial reduction result tests should validate shape removal, one-based bounds, allocation failure reporting, and invalid `DIM`.
- Environment/inquiry helpers should test invalid descriptor rejection and `STAT=`/`ERRMSG=` behavior through callers.
