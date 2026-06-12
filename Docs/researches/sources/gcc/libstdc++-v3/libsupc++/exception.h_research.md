# Research: sources/gcc/libstdc++-v3/libsupc++/exception.h

## Purpose
Defines the base `std::exception` type and its public contract for derived standard-library exceptions.

## Important APIs/Data Structures
Key exported or locally significant symbols are _GLIBCXX_VISIBILITY, exception. Visible dependencies include <bits/c++config.h>, with important configuration macros such as __EXCEPTION_H.

## Control Flow
Most behavior is inline. The base class constructor is trivial, and user-facing control flow consists mainly of virtual dispatch to `what()` and the destructor.

## Dependencies
Direct includes are <bits/c++config.h>.

## Integration Points
This is pulled in by the public `<exception>` header and underlies all standard-library exception hierarchies that derive from `std::exception`.

## Risks
The file is small, but many of these runtime units are ABI-sensitive and can fail in nonlocal ways if signatures, layouts, or compile-time configuration assumptions change.

## Test/Build Signals
Successful `libsupc++` compilation and targeted runtime coverage of the corresponding language feature are the primary validation signals.
