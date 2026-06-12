# Research: sources/llvm-project/libcxx/include/__memory/addressof.h

## Purpose
Provides libc++'s `std::addressof` implementation and internal helpers for obtaining real object addresses even when `operator&` is overloaded.

## Important APIs/Data Structures
Defines `addressof(T&)`, deletes `addressof(const T&&)` outside C++03, and supplies internal address helpers with Objective-C ARC special handling.

## Control Flow
The main path uses compiler builtins or equivalent implementation to bypass overloaded address-of operators. Deleted rvalue overload prevents taking addresses of temporary const objects through the public API.

## Dependencies
Depends on `__config` and compiler feature macros.

## Integration Points
Used heavily by allocator, destroy, mdspan mapping, and smart-pointer internals where real storage addresses are required.

## Risks
Compiler/ARC branches must preserve ABI and language-mode behavior. Incorrect implementation can break overloaded `operator&` types throughout the library.

## Test/Build Signals
Signals include overloaded address-of tests, const rvalue deletion tests, Objective-C ARC builds, and constexpr availability by language mode.
