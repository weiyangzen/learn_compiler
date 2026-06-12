# Research: sources/llvm-project/flang/include/flang/Runtime/misc-intrinsic.h

## Purpose
Declares miscellaneous runtime intrinsic helpers not grouped elsewhere, currently file rename and `TRANSFER` support.

## Important APIs/Data Structures
- `Rename(const Descriptor &path1, const Descriptor &path2, const Descriptor *status, const char *sourceFile, int line)`.
- `Transfer(Descriptor &result, const Descriptor &source, const Descriptor &mold, const char *sourceFile, int line)`.
- `TransferSize(..., std::int64_t size)` variant for `TRANSFER` with `SIZE=`.

## Control Flow
`Rename` receives descriptor-backed path strings and optional status output. `Transfer` establishes the result descriptor using source bytes and mold shape/type semantics; `TransferSize` additionally constrains result size.

## Dependencies
Includes `entry-names.h` and `<cstdint>`, and forward-declares `Descriptor`.

## Integration Points
Used by lowering for the `RENAME` extension/intrinsic support and Fortran `TRANSFER` transformational intrinsic.

## Risks
`TRANSFER` is byte-level and therefore sensitive to element size, padding, mold shape, and requested size. `Rename` is OS-dependent and must handle path character lengths and status reporting correctly.

## Test/Build Signals
Tests should exercise scalar and array `TRANSFER`, `SIZE=`, different mold types, zero-size transfers, and rename success/failure paths with optional status. Build signal is availability of the three runtime symbols.
