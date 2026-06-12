# Research: sources/llvm-project/libcxx/include/__iterator/data.h

## Purpose
Provides `std::data` overloads for containers, arrays, and initializer lists.

## Important APIs/Data Structures
Defines `data(Container&)`, `data(const Container&)`, array overload returning the array pointer, and initializer_list overload returning `begin()`.

## Control Flow
Container overloads call `.data()`, array overload returns the array object as pointer, and initializer_list overload returns its begin pointer.

## Dependencies
Uses `initializer_list`, `size_t`, and noexcept/decltype forwarding through libc++ config macros. Observed includes in this header: `__config`, `initializer_list`. Feature/availability gates observed: C++17.

## Integration Points
Used by contiguous-range utilities and public `<iterator>`/container access APIs.

## Risks
Noexcept and return type deduction must reflect the underlying `.data()` exactly. Initializer-list data has the same lifetime caveats as the initializer list itself.

## Test/Build Signals
Cover mutable/const containers, arrays, initializer_list, noexcept propagation, constexpr use, and custom containers with unusual `.data()` return types.
