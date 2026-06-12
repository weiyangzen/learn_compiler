# Research: sources/llvm-project/libcxx/include/__memory/construct_at.h

## Purpose
Implements `construct_at`, `destroy_at`, and internal construction/destruction helpers.

## Important APIs/Data Structures
Defines public `std::construct_at` in C++20, internal `std::__construct_at`, internal `std::__destroy_at`, and public `std::destroy_at` in C++17 and later.

## Control Flow
Construction asserts non-null and uses placement new with forwarded arguments. Destruction asserts non-null and either recursively destroys arrays in C++20 mode or calls the object's destructor.

## Dependencies
Uses `addressof`, placement new/delete declarations, array traits, `declval`, forwarding, and assertion macros.

## Integration Points
Allocator traits, ranges construct/destroy CPOs, and uninitialized algorithms delegate to these helpers.

## Risks
Array destruction behavior depends on language mode. Null pointers are diagnosed through libc++ assertions but remain caller contract violations.

## Test/Build Signals
Cover scalar and array destruction, constexpr construction in C++20, null assertion tests, SFINAE constraints, and allocator-traits fallback use.
