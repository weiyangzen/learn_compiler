# Research: sources/llvm-project/libcxx/include/__filesystem/perm_options.h

## Purpose
This header defines options controlling how `std::filesystem::permissions` applies permission bits.

## Important APIs/Data Structures
It defines `enum class perm_options : unsigned char` with `replace`, `add`, `remove`, and `nofollow`, plus inline bitwise and compound assignment operators.

## Control Flow
Only compile-time inline bitwise operations are present. The API is gated on C++17.

## Dependencies
It depends only on `<__config>`.

## Integration Points
`operations.h` accepts `perm_options` in public `permissions` overloads and forwards them to exported `__permissions`.

## Risks
Invalid combinations such as multiple operation modes are represented by the bitmask and must be diagnosed or interpreted by implementation code outside this header.

## Test/Build Signals
Tests should cover bitwise operators, default `replace` use in `permissions`, `nofollow` behavior on symlinks, and invalid option combinations.
