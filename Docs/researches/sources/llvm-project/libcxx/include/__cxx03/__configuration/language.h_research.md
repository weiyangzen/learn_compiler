# Research: sources/llvm-project/libcxx/include/__cxx03/__configuration/language.h

## Purpose
`language.h` detects core C++ language feature availability relevant to libc++ configuration.

## Important APIs/Data Structures
It defines `_LIBCPP_HAS_NO_RTTI` when RTTI is unavailable and `_LIBCPP_HAS_NO_EXCEPTIONS` when exceptions are unavailable.

## Control Flow
The header checks feature-test macros `__cpp_rtti` and `__cpp_exceptions` and defines negative capability macros when the feature is absent or too old.

## Dependencies
It depends on `config_site_shim.h` and compiler-provided language feature-test macros.

## Integration Points
Availability, exception-using headers, RTTI-dependent utilities, and abort/error paths use these macros to select viable declarations and implementations.

## Risks
Compiler feature macros must accurately reflect command-line settings like `-fno-exceptions` and `-fno-rtti`. Incorrect detection can expose code that fails to compile or link.

## Test/Build Signals
Build signals include expected macro definitions under normal, no-exceptions, and no-rtti builds. Tests should compile representative headers in each mode.
