# Research: sources/llvm-project/libcxx/test/support/deleter_types.h

## Purpose
Defines many smart-pointer deleter test types with different copyability, moveability, const-callability, state transfer, pointer typedefs, and default-construction behavior.

## Important APIs/data structures
`Deleter<T>` is move-only in C++11 and copy-stealing in C++03, with array specialization. `CDeleter`, `NCDeleter`, `NCConstDeleter`, and `CopyDeleter` model copyable, non-copyable, const-callable, and copy-preserving variants. `test_deleter_base` and `test_deleter<T>` track live deleters and deallocation count while deleting address-of. `PointerDeleter<T, ID>` uses `min_pointer` as its `pointer` typedef. `DefaultCtorDeleter` intentionally leaves state uninitialized while callable.

## Control flow
Deleters store integer state, assert state validity in destructors, and call `delete` or `delete[]`. Move operations transfer state and clear the source. Swap overloads rotate state via move operations.

## Dependencies
Uses `<cstddef>`, `<type_traits>`, `<utility>`, `<cassert>`, `test_macros.h`, and `min_allocator.h`.

## Integration points
Used by `unique_ptr` and related smart-pointer tests to verify deleter storage, conversion, pointer type selection, array deletion, swap, and default-construction constraints.

## Risks
Static counters in `test_deleter_base` are global and require test isolation. Many types are deliberately non-copyable or have private conversion constructors, so accidental unsupported operations fail at compile time.

## Test/build signals
Runtime assertions catch destroyed or invalid deleter state and deallocation calls. Compile-time failures validate copy, move, conversion, and pointer typedef constraints.
