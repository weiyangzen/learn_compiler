# Research: sources/llvm-project/libcxx/include/__functional/compose.h

## Purpose
This C++20 internal header implements a compositional call wrapper used by libc++ to call one function on the result of another.

## Important APIs/Data Structures
`__compose_op` invokes `f1(f2(args...))` using `std::invoke`. `__compose_t` stores both callables through `__perfect_forward`. `__compose` constructs the decayed wrapper.

## Control Flow
At construction, both callables are decayed and stored. At invocation, the wrapper forwards its stored callables and runtime arguments, evaluates the inner callable first, and passes that result to the outer callable.

## Dependencies
It depends on `invoke`, `perfect_forward`, `decay_t`, and forwarding utilities.

## Integration Points
This is an internal building block for libc++ functional/ranges machinery that needs a projection-like composed callable while preserving standard call-wrapper cv/ref behavior.

## Risks
Nested invocation makes noexcept and return type deduction dependent on both callables. Any value-category regression in `__perfect_forward` affects composition semantics.

## Test/Build Signals
Signals include internal users' tests, direct libc++ tests if present for `__compose`, constexpr use, noexcept propagation, ref-qualified callable invocation, and invalid-call SFINAE.
