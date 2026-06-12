# Research: sources/llvm-project/libcxx/test/libcxx/atomics/atomics.syn/wait.native.compile.pass.cpp

## Purpose
Verifies that libc++ only enables native atomic wait for types satisfying platform size, alignment, and representation requirements.

## Important APIs/Data Structures
Defines `Data<Size, Align>` and checks `std::__has_native_atomic_wait<T>` plus `std::has_unique_object_representations_v`.

## Control Flow
Static assertions first require native wait support for `std::__cxx_contention_t`. On Apple with size-based native wait ABI, they accept 4- and 8-byte naturally aligned data and reject over-aligned/non-unique, too-small, and under-aligned cases.

## Dependencies
Includes `<atomic>`, `<cstddef>`, and `<type_traits>`. Requires C++20 and threads.

## Integration Points
Guards the compile-time trait used to decide whether atomic objects can be passed directly to platform wait primitives.

## Risks
Most checks are platform-gated, so non-Apple or ABI-different builds cover only the contention-token assertion. Trait behavior is internal ABI surface.

## Test/Build Signals
Compile-time static assertions are the only signal.
