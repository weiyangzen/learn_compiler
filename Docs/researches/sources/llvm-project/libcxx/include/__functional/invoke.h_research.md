# Research: sources/llvm-project/libcxx/include/__functional/invoke.h

## Purpose
This header exposes public `std::invoke` and C++23 `std::invoke_r` wrappers around libc++'s internal invocation machinery.

## Important APIs/Data Structures
`invoke(Fn&&, Args&&...)` returns `invoke_result_t` and forwards to `std::__invoke`. `invoke_r<Result>(Fn&&, Args&&...)` requires `is_invocable_r_v` and forwards through `std::invoke`, converting or discarding the result as required.

## Control Flow
`invoke` is a direct forwarding call. `invoke_r` branches at compile time for `void` result: it discards the invoked result for `void`, otherwise returns the invoked value. A placeholder static assertion marks a future check for reference binding to temporaries.

## Dependencies
It depends on invoke type traits, `is_void`, forwarding utilities, and `__config`.

## Integration Points
Most modern functional wrappers in this subset use `std::invoke`: `bind_front`, `bind_back`, `compose`, `not_fn`, `reference_wrapper`, and public users through `<functional>`.

## Risks
Noexcept and return type deduction must exactly track the underlying invocation traits. `invoke_r` has a noted TODO for temporary-to-reference protection, so changes in type-trait support may need updates here.

## Test/Build Signals
Tests should cover free functions, member functions, member data, reference wrappers, function objects, noexcept propagation, `invoke_r` conversions, `void` result handling, and invalid invocations.
