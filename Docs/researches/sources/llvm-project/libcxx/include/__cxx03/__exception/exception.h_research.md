# Research: sources/llvm-project/libcxx/include/__cxx03/__exception/exception.h

## Purpose
Defines the C++03 `std::exception` and `std::bad_exception` root exception types, with special ABI-compatible handling for VCRuntime.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `__std_exception_data`, `exception`, `__data_`, `bad_exception`, `_LIBCPP_EXPORTED_FROM_ABI`. Notable configuration or feature switches include `_LIBCPP_ABI_VCRUNTIME`.

## Control Flow
The header exposes declarations or small inline wrappers selected by ABI and exception-support macros. Runtime behavior is supplied by libc++ and the platform C++ exception ABI.

## Dependencies
Direct includes: `<__cxx03/__config>`.

## Integration Points
Integrated with `<exception>`, libc++ runtime support, and platform C++ ABI entry points.

## Risks
Exception APIs are ABI-sensitive and must work with exceptions enabled or disabled. Ownership of captured exceptions, handler state, and versioned namespace choices must stay compatible with the runtime.

## Test/Build Signals
Compile with exceptions enabled and disabled; run ABI and behavior tests for handlers, `exception_ptr`, nested rethrow, and terminate paths where applicable.
