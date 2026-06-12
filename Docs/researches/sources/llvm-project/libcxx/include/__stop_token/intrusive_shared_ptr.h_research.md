# Research: sources/llvm-project/libcxx/include/__stop_token/intrusive_shared_ptr.h

## Purpose
Implements `__intrusive_shared_ptr`, a small shared pointer for objects whose atomic reference count is stored inside the object.

## Important APIs/Data Structures
`__intrusive_shared_ptr_traits<_Tp>` must expose `__get_atomic_ref_count(_Tp&)`. `__intrusive_shared_ptr<_Tp>` stores `_Tp* __raw_ptr_`, increments on construction/copy, transfers on move, decrements on destruction, and deletes when the count reaches zero.

## Control Flow
Copy assignment increments the new target before decrementing the old target to handle self/aliasing cases. Move assignment uses move construction plus swap. Reference increments are relaxed; decrements are acq_rel and delete on transition from one to zero.

## Dependencies
Uses atomic memory orders, `addressof`, reference type traits, move/swap utilities, and nullable pointer comparison.

## Integration Points
`stop_source`, `stop_token`, and `stop_callback` hold `__intrusive_shared_ptr<__stop_state>`. `stop_state.h` specializes the traits for `__stop_state`.

## Risks
Correctness depends on every owner using the intrusive pointer and the traits returning a reference to a valid atomic counter. Deletion happens in the decrement path, so use-after-release bugs are severe.

## Test/Build Signals
Available in C++20 and later. Tests should cover copy/move/swap/null behavior, delete-at-zero, increment-before-decrement assignment, equality with null, and trait static assertion.
