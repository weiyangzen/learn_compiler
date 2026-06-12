# Research: sources/gcc/libstdc++-v3/libsupc++/pure.cc

## Purpose
Implements the ABI stubs called for pure-virtual and deleted-virtual dispatch failures. Both paths optionally print a diagnostic and then terminate.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_pure_virtual, __cxa_deleted_virtual. Visible dependencies include <bits/c++config.h>, <cxxabi.h>, "unwind-cxx.h", <unistd.h>, <cstdio>, with important configuration macros such as writestr.

## Control Flow
Each ABI stub optionally writes a fixed diagnostic to standard error and then calls `std::terminate()`. There is no recovery path.

## Dependencies
Direct includes are <bits/c++config.h>, <cxxabi.h>, "unwind-cxx.h", <unistd.h>, <cstdio>.

## Integration Points
The implementation plugs directly into compiler-generated runtime hooks such as local static initialization, TLS destructor registration, or virtual-call failure handling.

## Risks
The file is small, but many of these runtime units are ABI-sensitive and can fail in nonlocal ways if signatures, layouts, or compile-time configuration assumptions change.

## Test/Build Signals
Successful `libsupc++` compilation and targeted runtime coverage of the corresponding language feature are the primary validation signals.
