# Research: sources/gcc/libstdc++-v3/libsupc++/cxxabi_init_exception.h

## Purpose
Declares low-level exception object allocation and initialization entry points such as `__cxa_allocate_exception` and `__cxa_init_primary_exception`, plus the destructor calling convention macros they depend on.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_refcounted_exception, __cxa_allocate_exception, __cxa_free_exception, __cxa_init_primary_exception. Visible dependencies include <stddef.h>, <bits/c++config.h>, with important configuration macros such as _CXXABI_INIT_EXCEPTION_H, _GLIBCXX_CDTOR_CALLABI, _GLIBCXX_HAVE_CDTOR_CALLABI. The header revolves around `__cxa_refcounted_exception` as a forward-declared storage contract and the `__cxa_cdtor_type` callback shape used to destroy exception payloads.

## Control Flow
The file only declares control points. Runtime code calls into `__cxa_allocate_exception`, initializes the header with `__cxa_init_primary_exception`, and eventually frees storage with the paired deallocation entry points.

## Dependencies
Direct includes are <stddef.h>, <bits/c++config.h>.

## Integration Points
This header is included by `cxxabi.h`, `exception_ptr.h`, and exception-runtime `.cc` files so they agree on how exception objects are allocated and initialized.

## Risks
The file is small but ABI-sensitive: object layout, destructor callback calling convention, and allocation entry point signatures must exactly match the implementation in the EH runtime.

## Test/Build Signals
Successful compilation of exception runtime files and public headers that include it is the first signal. Runtime confidence comes from throw/catch, `exception_ptr`, and nested-exception tests that exercise exception object creation and destruction.
