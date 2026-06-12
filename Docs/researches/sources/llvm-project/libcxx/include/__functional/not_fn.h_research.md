# Research: sources/llvm-project/libcxx/include/__functional/not_fn.h

## Purpose
This header implements `std::not_fn`, a modern predicate-negating call wrapper, and the C++26 NTTP overload.

## Important APIs/Data Structures
`__not_fn_op` invokes a callable through `std::invoke` and applies logical negation. `__not_fn_t<Fn>` stores the callable using `__perfect_forward`. The C++26 `__nttp_not_fn_t<Fn>` stores no callable object because `Fn` is a template argument.

## Control Flow
The object overload decays and stores the callable, then invocation forwards through `std::invoke` and returns `!result`. The NTTP overload returns a stateless wrapper and rejects null function or member pointers at compile time.

## Dependencies
It depends on `invoke`, `perfect_forward`, decay and constructibility traits, pointer/member-pointer traits, and forwarding utilities.

## Integration Points
`not_fn` is the modern replacement for deprecated `not1` and `not2`, sharing call-wrapper forwarding machinery with `bind_front`, `bind_back`, and `compose`.

## Risks
The wrapper must preserve cv/ref-qualified invocation and noexcept deduction. Logical negation return type can be user-defined, so decltype/noexcept must not force an early bool conversion.

## Test/Build Signals
Tests should cover lvalue/rvalue/const wrappers, move-only predicates where allowed, user-defined `operator!`, noexcept propagation, invalid call SFINAE, NTTP null rejection, and C++17/C++26 availability.
