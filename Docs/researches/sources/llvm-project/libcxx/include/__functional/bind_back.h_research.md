# Research: sources/llvm-project/libcxx/include/__functional/bind_back.h

## Purpose
This header implements libc++'s C++20 internal `__bind_back` helper and C++23 public `std::bind_back`, binding arguments to the end of a callable's argument list.

## Important APIs/Data Structures
`__bind_back_op<N>` invokes a callable with unbound call arguments followed by tuple-stored bound arguments. `__bind_back_t` derives from `__perfect_forward` to provide cv/ref-qualified call operators. `__bind_back` is the internal constructor and `bind_back` is the public C++23 API.

## Control Flow
Construction decays and stores the callable plus bound arguments in a tuple. Invocation forwards the callable and call-time arguments, then expands the bound tuple at the end using an index sequence.

## Dependencies
It depends on `std::invoke`, `__perfect_forward`, decay traits, forwarding utilities, integer sequences, and `tuple`.

## Integration Points
It is a shared call-wrapper utility used by public `<functional>` and potentially other libc++ internals that need end-binding behavior. It relies on `perfect_forward.h` for correct value-category propagation.

## Risks
The main risks are incorrect cv/ref propagation, tuple lifetime assumptions, and public C++23 constraints. The static assertions in the public API must match standard constructibility and move-constructibility requirements.

## Test/Build Signals
Tests should cover lvalue/rvalue/const call wrappers, noexcept propagation, move-only callables or bound values where allowed, SFINAE and diagnostics for invalid construction, and C++20 internal versus C++23 public availability.
