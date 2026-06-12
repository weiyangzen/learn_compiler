# Research: sources/gcc/libstdc++-v3/include/ext/pointer.h

## Purpose
This header implements a reusable custom-pointer framework for libstdc++ extensions. It lets allocators expose non-raw pointer types that still behave enough like native pointers to work with standard containers and algorithms.

## Important APIs/data structures
- Storage policies: `_Std_pointer_impl<_Tp>` and `_Relative_pointer_impl<_Tp>`.
- `_Pointer_adapter<_Storage_policy>` supplies pointer syntax, arithmetic, conversions, dereference, indexing, boolean tests, and comparisons.
- Helper traits: `_Reference_type`, `_Unqualified_type`.
- C++11+ integration: `std::pointer_traits` specialization and `indirectly_readable_traits` specialization.

## Control flow
The adapter delegates actual pointer storage to the policy via `get()` and `set()`. Arithmetic and comparisons are mostly thin wrappers around the raw pointer value returned by the policy. Relative-pointer storage converts between absolute addresses and offsets from `this`, using `1` as a null sentinel.

## Dependencies
It depends on `<stdint.h>`, iterator base traits, `ext/cast.h`, `ext/type_traits.h`, and in newer modes `<bits/ptr_traits.h>`, `<bits/move.h>`, and `<iterator>`. Hosted builds also enable stream insertion for debugging.

## Integration points
Allocator implementations can declare `pointer` and `const_pointer` as `_Pointer_adapter<Policy>`. Standard library code then consumes that type through `pointer_traits`, iterator traits, and the overloaded operators defined here. The relative-pointer policy is specifically aimed at shared-memory data structures.

## Risks
Relative pointers assume stable relative placement and use low-level integer reinterpretation; that is fragile across unusual address models or corrupted offsets. The operator surface is large and easy to break with ambiguous overload resolution. There is also a lot of compatibility code for pre-C++11 semantics, so behavior varies by language mode.

## Test/build signals
This header’s value is compile compatibility. Strong signals are allocator/container instantiations using adapter pointers, pointer arithmetic tests, conversions across cv-qualified or base/derived element types, `pointer_traits::rebind`, and relative-pointer round trips in shared-memory-like layouts.
