# Research: sources/gcc/libstdc++-v3/include/bits/new_except.h

## Purpose
`bits/new_except.h` defines the exception types used by allocation APIs in `<new>`, chiefly `std::bad_alloc` and `std::bad_array_new_length`.

## Important APIs/Data Structures
- `class bad_alloc : public exception`.
- `class bad_array_new_length : public bad_alloc` in C++11 and later.
- Version-dependent destructor and `what()` declarations, with inline constexpr definitions for newer language modes and out-of-line ABI-preserving declarations for older ones.

## Control Flow
- There is almost no runtime logic in the header itself.
- Construction is trivial and noexcept/throw-qualified according to standard mode.
- In newer modes, `what()` returns fixed string literals inline.
- In older modes, the header declares virtual members that are defined elsewhere to preserve ABI and exception object layout.

## Dependencies
- `bits/c++config.h` for configuration and visibility.
- `bits/exception_defines.h` and `bits/exception.h` for the `std::exception` base and exception ABI conventions.

## Integration Points
- Used by allocation helpers in `bits/new_throw.h` and by allocator code such as `bits/new_allocator.h`.
- The types form part of the public `<new>` ABI, even though this file is an internal implementation header.
- Exception dispatch and RTTI users rely on the exact inheritance hierarchy defined here.

## Risks
- This header is ABI-sensitive: virtual function layout, inline-vs-out-of-line definitions, and `what()` strings must remain compatible.
- Newer constexpr exception support introduces another configuration axis that must stay consistent with the runtime library.
- `bad_array_new_length` only exists in C++11+, so mixed-mode assumptions can break portability.

## Test/Build Signals
- Good signals are throw/catch tests for both exception types and `what()` string checks in the applicable standard modes.
- ABI-oriented builds should watch for vtable, inline definition, and symbol changes.
- Allocation overflow paths in allocators provide indirect runtime coverage of these types.
