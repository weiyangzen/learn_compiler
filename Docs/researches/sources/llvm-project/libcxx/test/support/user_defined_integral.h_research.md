# Research: sources/llvm-project/libcxx/test/support/user_defined_integral.h

## Purpose
Defines a literal wrapper around int that behaves like a user-defined integral-like type.

## Important APIs/Data Structures
UserDefinedIntegral, constexpr constructor, operator int() const.

## Control Flow
Construction stores an int and conversion returns it, allowing tests to check APIs that accept integral-convertible user types rather than only built-in integers.

## Dependencies
Depends on test_macros.h for constexpr portability.

## Integration Points
Integrated into container, iterator, allocator, and algorithm tests where user-defined integral conversion is part of overload or SFINAE behavior.

## Risks
Implicit conversion can select surprising overloads; the helper should remain minimal to avoid accidentally satisfying stronger arithmetic requirements.

## Test/Build Signals
Compile-time overload resolution and runtime equality/arithmetic assertions in downstream tests are the signals.
