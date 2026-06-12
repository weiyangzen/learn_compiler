# Research: sources/llvm-project/libcxx/include/__functional/bind_front.h

## Purpose
This header implements `std::bind_front` and, in newer language modes, the non-type-template-parameter overload. It binds arguments to the front of a callable's argument list.

## Important APIs/Data Structures
`__bind_front_op` invokes `std::invoke` with the stored callable and bound arguments first. `__bind_front_t` uses `__perfect_forward` for the normal object-storing wrapper. C++26 pieces include `__nttp_bind_front_t`, `__nttp_bind_without_bound_args_t`, and `bind_front<auto Fn>(args...)`.

## Control Flow
The C++20 overload decays and stores callable and bound arguments, then invocation expands stored values before call-time arguments. The C++26 NTTP overload stores only bound arguments because the callable is a template argument; it rejects null function or member pointers at compile time.

## Dependencies
It depends on `invoke`, `perfect_forward`, construction/move traits, pointer/member-pointer traits, forwarding utilities, and integer sequence support for the NTTP path.

## Integration Points
This is part of the public `<functional>` call-wrapper surface and shares `perfect_forward.h` machinery with `bind_back`, `not_fn`, and `compose`.

## Risks
Value-category propagation and noexcept calculation are easy to regress. NTTP overload availability and null pointer static assertions are standard-version-sensitive. The wrapper must not accidentally accept non-movable or non-constructible decayed state.

## Test/Build Signals
Tests should cover front argument order, cv/ref-qualified invocation, noexcept, move-only state, invalid constructibility diagnostics, member pointers, null NTTP rejection, and standard-mode availability from C++20 and C++26.
