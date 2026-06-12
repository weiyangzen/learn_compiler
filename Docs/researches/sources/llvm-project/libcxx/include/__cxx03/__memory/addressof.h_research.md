# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/addressof.h

## Purpose
Implements `std::addressof` for C++03 libc++, including Objective-C ownership-qualified pointer references when those qualifiers are enabled.

## Important APIs/Data Structures
`addressof(T&)` returns the real object address through `__builtin_addressof`. Additional overloads cover `__strong`, `__weak`, `__autoreleasing`, and `__unsafe_unretained` qualified references under `_LIBCPP_HAS_OBJC_ARC`.

## Control Flow
The generic overload bypasses overloaded `operator&` by calling the compiler builtin. ARC-specific overloads return the address of qualified references directly so Objective-C ownership qualifiers are preserved in the pointer type.

## Dependencies
Depends on `__config`; implementation correctness depends on compiler support for `__builtin_addressof` and, conditionally, Objective-C ARC qualifiers.

## Integration Points
Used broadly by allocator, memory, iterator, and utility code whenever libc++ must obtain an object's actual address independent of user-defined address-of operators.

## Risks
Any fallback away from the builtin would risk invoking overloaded `operator&`. ARC overloads are configuration-sensitive and must preserve qualifiers without changing ownership semantics.

## Test/Build Signals
Build signals are successful compilation with and without Objective-C ARC. Test signals include classes with overloaded `operator&`, const/volatile references through dependent code, and ARC-qualified reference address retrieval.
