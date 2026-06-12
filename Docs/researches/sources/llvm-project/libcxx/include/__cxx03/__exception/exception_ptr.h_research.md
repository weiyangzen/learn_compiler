# Research: sources/llvm-project/libcxx/include/__cxx03/__exception/exception_ptr.h

## Purpose
Implements the public `std::exception_ptr` handle and `make_exception_ptr`, bridging libc++ headers to either Itanium ABI exception machinery or Microsoft ABI support.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `throw`, `__cxa_exception`, `_LIBCPP_EXPORTED_FROM_ABI`, `__from_native_exception_pointer`, `make_exception_ptr`, `exception_ptr`, `__ptr_`, `current_exception`, `rethrow_exception`, `_Ep2`, `sizeof`, `typeid`, `__destroy_at`, `catch`, `__cxa_free_exception`, `abort`, `swap`, `__copy_exception_ptr`, `__GetExceptionInfo`. Notable configuration or feature switches include `_LIBCPP_ABI_MICROSOFT`, `_WIN32`, `_LIBCPP_HAS_NO_EXCEPTIONS`.

## Control Flow
The header exposes declarations or small inline wrappers selected by ABI and exception-support macros. Runtime behavior is supplied by libc++ and the platform C++ exception ABI.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__exception/operations.h>`, `<__cxx03/__memory/addressof.h>`, `<__cxx03/__memory/construct_at.h>`, `<__cxx03/__type_traits/decay.h>`, `<__cxx03/cstddef>`, `<__cxx03/cstdlib>`, `<__cxx03/new>`, `<__cxx03/typeinfo>`.

## Integration Points
Integrated with `<exception>`, libc++ runtime support, and platform C++ ABI entry points.

## Risks
Exception APIs are ABI-sensitive and must work with exceptions enabled or disabled. Ownership of captured exceptions, handler state, and versioned namespace choices must stay compatible with the runtime.

## Test/Build Signals
Compile with exceptions enabled and disabled; run ABI and behavior tests for handlers, `exception_ptr`, nested rethrow, and terminate paths where applicable.
