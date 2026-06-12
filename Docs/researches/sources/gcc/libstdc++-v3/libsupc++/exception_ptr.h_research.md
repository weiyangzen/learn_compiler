# Research: sources/gcc/libstdc++-v3/libsupc++/exception_ptr.h

## Purpose
Declares `std::exception_ptr`, `current_exception`, `rethrow_exception`, and related helper templates. It is the user-facing interface for capturing and transporting exceptions across threads and API boundaries.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_exception_type, __cxa_allocate_exception, __cxa_init_primary_exception, __cxa_free_exception. Visible dependencies include <bits/c++config.h>, <bits/exception_defines.h>, <bits/cxxabi_init_exception.h>, <typeinfo>, <new>, <bits/move.h>, with important configuration macros such as _EXCEPTION_PTR_H, _GLIBCXX_EH_PTR_USED. The central type is `std::__exception_ptr::exception_ptr`, which stores an opaque exception object pointer and exposes reference-management, boolean conversion, swap, type-query, and friend access for capture/rethrow helpers.

## Control Flow
Most behavior is inline: constructors and destructor adjust reference counts, `operator bool` tests for null, `swap` exchanges opaque pointers, and friend declarations route capture/rethrow logic into the private storage hooks.

## Dependencies
Direct includes are <bits/c++config.h>, <bits/exception_defines.h>, <bits/cxxabi_init_exception.h>, <typeinfo>, <new>, <bits/move.h>.

## Integration Points
The interface integrates with `nested_exception.h`, `eh_ptr.cc`, and user code that needs to capture exceptions across thread or callback boundaries.

## Risks
The file is small, but many of these runtime units are ABI-sensitive and can fail in nonlocal ways if signatures, layouts, or compile-time configuration assumptions change.

## Test/Build Signals
Successful `libsupc++` compilation and targeted runtime coverage of the corresponding language feature are the primary validation signals.
