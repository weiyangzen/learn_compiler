# Research: sources/llvm-project/libcxx/src/exception.cpp

## Purpose
Selects and includes the runtime-specific exception and exception_ptr implementation backend for libc++.

## Important APIs/Data Structures
Brings in implementations for exception handling APIs from MSVC, libc++abi, libcxxrt, libsupc++/glibcxx, or fallback/unimplemented paths.

## Control Flow
Preprocessor ABI macros choose one support/runtime `.ipp` family, with fallback code and atomic support where no external ABI supplies the needed pieces.

## Dependencies
Depends on ABI selection macros such as `_LIBCPP_ABI_MICROSOFT`, `LIBCXX_BUILDING_LIBCXXABI`, and support runtime implementation files. Direct includes observed in the file include `__config`, `support/runtime/exception_msvc.ipp`, `support/runtime/exception_pointer_msvc.ipp`, `support/runtime/exception_libcxxabi.ipp`, `support/runtime/exception_pointer_cxxabi.ipp`, `support/runtime/exception_libcxxrt.ipp`, `support/runtime/exception_pointer_cxxabi.ipp`, `support/runtime/exception_glibcxx.ipp`, `support/runtime/exception_pointer_glibcxx.ipp`, `include/atomic_support.h`. Notable gates/macros include `LIBCXX_BUILDING_LIBCXXABI`, `LIBCXX__`, `_LIBCPP_ABI_MICROSOFT`, `_LIBCPP_DISABLE_DEPRECATION_WARNINGS`, `_LIBCPP_ENABLE_CXX20_REMOVED_UNCAUGHT_EXCEPTION`.

## Integration Points
Central bridge between libc++ headers and the configured C++ ABI runtime.

## Risks
Wrong backend selection causes link failures or incompatible exception semantics; exception_ptr support varies by ABI.

## Test/Build Signals
Exception, nested_exception, exception_ptr, and ABI configuration tests validate it.
