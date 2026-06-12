# Research: sources/llvm-project/libcxx/test/std/concepts/concepts.lang/concept.copyconstructible/copy_constructible.compile.pass.cpp

## Purpose
This compile-only test validates `std::copy_constructible<T>`, especially how it differs from `std::move_constructible<T>` for rvalue references, move-only types, mutable-copy signatures, explicit copy constructors, and deleted operations.

## Important APIs/Data Structures
The main API is `std::copy_constructible` from `<concepts>`. Shared fixture types come from `"type_classification/moveconstructible.h"` and include defaulted, deleted, move-only, nonmovable, and member-reference variants. Local structs in `CopyConstructibleTests` isolate copy-constructor and copy-assignment declarations.

## Control Flow
There is no runtime control. Assertions are grouped into a namespace reusing move-constructible cases and a namespace dedicated to copy-construction edge cases.

## Dependencies
The file includes `<concepts>`, `<type_traits>`, and the libc++ type-classification helper header. It is disabled before C++20.

## Integration Points
The file ties the public `copy_constructible` concept to lower-level move/copy construction semantics and confirms that concept satisfaction is not accidentally inherited from move-only viability.

## Risks
The subtle cases are reference categories and constructors that accept non-const lvalue references. Explicit copy constructors must not satisfy `copy_constructible`, and deleting move operations can make otherwise copy-looking types fail.

## Test/Build Signals
Successful compilation is the only expected signal. Any mismatch in concept evaluation triggers a `static_assert` failure.
