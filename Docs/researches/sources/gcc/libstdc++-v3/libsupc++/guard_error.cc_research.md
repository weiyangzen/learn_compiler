# Research: sources/gcc/libstdc++-v3/libsupc++/guard_error.cc

## Purpose
Defines the concrete `__gnu_cxx::recursive_init_error` type that `guard.cc` throws when a static local recursively initializes itself.

## Important APIs/Data Structures
Key exported or locally significant symbols are recursive_init_error. Visible dependencies include <bits/c++config.h>, <cxxabi.h>.

## Control Flow
This file only defines the constructor and destructor bodies for the recursion-detection exception type.

## Dependencies
Direct includes are <bits/c++config.h>, <cxxabi.h>.

## Integration Points
The implementation plugs directly into compiler-generated runtime hooks such as local static initialization, TLS destructor registration, or virtual-call failure handling.

## Risks
The file is small, but many of these runtime units are ABI-sensitive and can fail in nonlocal ways if signatures, layouts, or compile-time configuration assumptions change.

## Test/Build Signals
Successful `libsupc++` compilation and targeted runtime coverage of the corresponding language feature are the primary validation signals.
