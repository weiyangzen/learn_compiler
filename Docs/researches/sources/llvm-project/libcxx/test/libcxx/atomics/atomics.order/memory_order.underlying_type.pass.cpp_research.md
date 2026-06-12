# Research: sources/llvm-project/libcxx/test/libcxx/atomics/atomics.order/memory_order.underlying_type.pass.cpp

## Purpose
Pins the ABI of `std::memory_order` by requiring it to keep the same underlying type as a comparable pre-C++20 unscoped enumeration.

## Important APIs/Data Structures
Defines `cpp17_memory_order` and compares `std::underlying_type` for it and `std::memory_order` using a `static_assert`.

## Control Flow
All behavior occurs at compile time. `main` is empty apart from returning 0.

## Dependencies
Includes `<atomic>`, `<type_traits>`, and `test_macros.h`.

## Integration Points
Integrates with libc++ ABI compatibility across language modes, especially the C++20 change that made `memory_order` a scoped enumeration.

## Risks
Changing the enum representation could break binary compatibility between objects built in different standard modes. The test checks type identity, not enumerator values.

## Test/Build Signals
Compile-time `static_assert` is the primary signal; the file references PR40977 in comments for the ABI motivation.
