# Research: sources/llvm-project/libcxx/test/libcxx/utilities/exception_guard.pass.cpp

## Purpose
Tests normal `std::__exception_guard` rollback, completion, move behavior, type properties, noexcept properties, constexpr support, and exception unwinding behavior.

## Important APIs/Data Structures
`std::__exception_guard`, `__complete`, move construction, type traits, `ASSERT_NOEXCEPT`, and exception throwing/catching.

## Control Flow
`test` checks rollback on scope exit, no rollback after completion, exactly one rollback after move, no rollback after moved completion, and type/noexcept properties. `test_exceptions` checks rollback during unwinding and no rollback when completed before or inside destructors.

## Dependencies
Includes private exception guard header, cassert, type_traits, utility, and `test_macros.h`; exceptions must be enabled.

## Integration Points
Covers the core transaction guard used internally by libc++ for strong-exception-safety rollbacks.

## Risks
Behavior differs with exception support and C++20 constexpr availability. Move-only, non-copyable semantics are important to preserve.

## Test/Build Signals
Passing means guard lifecycle behavior and compile-time properties match expectations.
