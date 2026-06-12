# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/type_traits.h

## Purpose
Provides a tiny Scudo-local subset of C++ type traits without depending on the full standard library.

## Important APIs/Data Structures
Templates include `removeConst`, `voidAdaptor`, `assertSameType`, `isPointer`, and `Conditional`.

## Control Flow
All behavior is compile-time type transformation or assertion; there is no runtime flow.

## Dependencies
No external dependencies beyond the C++ template language.

## Integration Points
Used by allocator headers that need SFINAE, pointer detection, or conditional type selection in low-level runtime code.

## Risks
This is intentionally minimal and not a complete replacement for `<type_traits>`; adding traits must preserve freestanding/runtime constraints.

## Test/Build Signals
Build signal is successful template instantiation. Test signal is compile-time static assertions in users.
