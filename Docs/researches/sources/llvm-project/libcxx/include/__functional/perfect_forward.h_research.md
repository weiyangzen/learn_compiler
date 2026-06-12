# Research: sources/llvm-project/libcxx/include/__functional/perfect_forward.h

## Purpose
This C++17 internal header implements libc++'s reusable perfect-forwarding call-wrapper base used by modern functional adapters.

## Important APIs/Data Structures
`__perfect_forward_impl<Op, index_sequence, BoundArgs...>` stores bound arguments in a tuple and defines four ref-qualified call operators: `&`, `const&`, `&&`, and `const&&`. `__perfect_forward<Op, Args...>` is the public-internal alias that supplies the index sequence.

## Control Flow
Construction initializes the tuple when it is constructible from the provided arguments. Each call operator checks at compile time whether `Op` is invocable with the stored arguments in that value category plus runtime arguments; valid overloads call `Op`, invalid overloads are deleted.

## Dependencies
It depends on size types, enable-if, invoke traits, constructibility traits, declval, forwarding/move utilities, integer sequences, and `tuple`.

## Integration Points
`bind_front`, `bind_back`, `not_fn`, and `compose` derive from this template to share standard call-wrapper forwarding behavior.

## Risks
This is a central helper for value-category correctness. Any mistake in tuple access, `std::move`, const propagation, deleted overload SFINAE, or noexcept calculation propagates to multiple public adapters.

## Test/Build Signals
Signals include tests for all dependent wrappers across lvalue/rvalue and const/non-const invocation, deleted invalid overloads, constexpr calls, noexcept propagation, and move-only bound state.
