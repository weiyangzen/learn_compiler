# Research: sources/llvm-project/libcxx/include/__utility/forward.h

## Purpose
Implements `std::forward`, preserving value category for forwarding references.

## Important APIs/Data Structures
Two overloads of `forward<T>` accept lvalue references to `remove_reference_t<T>` and return `T&&`; the rvalue overload contains a static assertion preventing forwarding an rvalue as an lvalue.

## Control Flow
Both overloads perform a `static_cast<T&&>`. Overload selection plus the assertion enforce correct forwarding-reference use.

## Dependencies
Depends on `remove_reference.h`, `is_reference`, and `__config`.

## Integration Points
Foundational for perfect forwarding in pair, vector, optional, tuple, and nearly every generic libc++ component.

## Risks
Incorrect template argument choice can cast to an unintended value category; the rvalue-as-lvalue assertion catches the most dangerous misuse.

## Test/Build Signals
Compile tests should cover lvalue/rvalue forwarding, const propagation, constexpr availability, and expected misuse diagnostics.
