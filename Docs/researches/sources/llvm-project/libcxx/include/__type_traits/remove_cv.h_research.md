# Research: sources/llvm-project/libcxx/include/__type_traits/remove_cv.h

## Purpose
Implements `std::remove_cv`, removing top-level const and volatile qualifiers.

## Important APIs/Data Structures
`remove_cv<T>`, internal `__remove_cv_t<T>`, and C++14 `remove_cv_t<T>` expose the transformed type.

## Control Flow
The header uses a compiler builtin where available; otherwise libc++ specializations peel cv qualifiers. The alias points at the selected implementation.

## Dependencies
Only includes `__config`.

## Integration Points
Core trait used by nearly every type-trait family and by utilities that canonicalize template arguments.

## Risks
Top-level-only semantics are important. References are unchanged, and pointee cv is not removed.

## Test/Build Signals
Static assertions should cover const, volatile, const volatile, references, pointers, arrays, and alias visibility.
