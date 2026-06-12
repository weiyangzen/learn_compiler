# Research: sources/llvm-project/libcxx/include/__cxx03/__exception/nested_exception.h

## Purpose
Provides `std::nested_exception`, `throw_with_nested`, and `rethrow_if_nested` for preserving an active exception chain in C++03-mode libc++.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `_LIBCPP_EXPORTED_FROM_ABI`, `nested_exception`, `__nested`, `_Tp`, `__throw_with_nested`, `__do_throw`, `throw_with_nested`, `_Up`, `__can_dynamic_cast`, `rethrow_if_nested`, `addressof`, `rethrow_nested`. Notable configuration or feature switches include `_LIBCPP_HAS_NO_EXCEPTIONS`.

## Control Flow
The header exposes declarations or small inline wrappers selected by ABI and exception-support macros. Runtime behavior is supplied by libc++ and the platform C++ exception ABI.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__exception/exception_ptr.h>`, `<__cxx03/__memory/addressof.h>`, `<__cxx03/__type_traits/decay.h>`, `<__cxx03/__type_traits/is_base_of.h>`, `<__cxx03/__type_traits/is_class.h>`, `<__cxx03/__type_traits/is_constructible.h>`, `<__cxx03/__type_traits/is_convertible.h>`, `<__cxx03/__type_traits/is_final.h>`, `<__cxx03/__type_traits/is_polymorphic.h>`, `<__cxx03/__utility/forward.h>`, `<__cxx03/cstddef>`.

## Integration Points
Integrated with `<exception>`, libc++ runtime support, and platform C++ ABI entry points.

## Risks
Exception APIs are ABI-sensitive and must work with exceptions enabled or disabled. Ownership of captured exceptions, handler state, and versioned namespace choices must stay compatible with the runtime.

## Test/Build Signals
Compile with exceptions enabled and disabled; run ABI and behavior tests for handlers, `exception_ptr`, nested rethrow, and terminate paths where applicable.
