# Research: sources/llvm-project/flang/include/flang/Evaluate/static-data.h

## Purpose
This header defines `StaticDataObject`, a shared object for representing constant static byte data with optional name, alignment, item byte size, and string conversion helpers.

## Important APIs/data structures
`StaticDataObject::Pointer` is a `std::shared_ptr<StaticDataObject>`, and objects are created through `Create()` because copy and move are deleted. Fields include `name_`, `alignment_`, `itemBytes_`, and raw `data_`.

Setters enforce nonnegative alignment and positive item byte size. `Push` overloads append narrow, UTF-16, or UTF-32 string data with optional big-endian handling. `AsString`, `AsU16String`, and `AsU32String` reconstruct typed strings. `AsFortran` formats the data.

## Control flow
The class is mostly a mutable container. Push and conversion methods are declared here and implemented elsewhere, likely converting between byte vectors and character representations according to `itemBytes` and endian choice.

## Dependencies
The header depends on `formatting.h`, `type.h`, common idioms for `CHECK`, standard integer/memory/optional/string/vector headers, and LLVM raw ostream declarations.

## Integration points
`expression.h` and `shape.h` treat static data object pointers as scalar expression-like values. Constant/static initializer code can store literal byte blobs in this representation.

## Risks
Shared ownership means mutation through one pointer affects all aliases. Endian-sensitive string push/extract methods must agree with target characteristics. Alignment and item byte invariants are enforced only in setters, not by direct `data()` mutation.

## Test/build signals
Tests should cover creation, shared pointer aliasing, setter checks, narrow/UTF-16/UTF-32 push and extraction, big-endian conversions, empty data, invalid item sizes, and Fortran formatting.
