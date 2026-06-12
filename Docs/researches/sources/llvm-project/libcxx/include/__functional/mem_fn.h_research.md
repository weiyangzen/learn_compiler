# Research: sources/llvm-project/libcxx/include/__functional/mem_fn.h

## Purpose
This header implements `std::mem_fn`, producing a callable wrapper around a pointer to member.

## Important APIs/Data Structures
`__mem_fn<T>` stores the member pointer and derives from `__weak_result_type<T>`. `mem_fn(R T::*)` constructs `__mem_fn<R T::*>`.

## Control Flow
Invocation forwards all arguments to `std::__invoke` with the stored member pointer, allowing the normal member-function/member-object invocation rules for objects, pointers, and reference wrappers.

## Dependencies
It depends on `binary_function`, `weak_result_type`, invoke traits, forwarding, and `__config`.

## Integration Points
`mem_fn` is a public `<functional>` adapter and shares invocation semantics with `invoke`, `bind`, and `reference_wrapper`.

## Risks
Correct behavior depends on `std::__invoke` handling all pointer-to-member cases. The wrapper's weak result typedef compatibility matters for old code.

## Test/Build Signals
Tests should cover member functions, data members, const members, object references, object pointers, reference wrappers, noexcept/constexpr modes, and legacy result typedef behavior where applicable.
