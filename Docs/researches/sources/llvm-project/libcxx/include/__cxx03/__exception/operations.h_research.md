# Research: sources/llvm-project/libcxx/include/__cxx03/__exception/operations.h

## Purpose
Declares exception runtime operations such as unexpected/terminate handlers, uncaught exception queries, and exception pointer rethrow/current operations.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `unexpected_handler`, `void`, `set_unexpected`, `get_unexpected`, `unexpected`, `terminate_handler`, `set_terminate`, `get_terminate`, `uncaught_exception`, `uncaught_exceptions`, `_LIBCPP_EXPORTED_FROM_ABI`, `current_exception`, `rethrow_exception`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
The header exposes declarations or small inline wrappers selected by ABI and exception-support macros. Runtime behavior is supplied by libc++ and the platform C++ exception ABI.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/cstddef>`.

## Integration Points
Integrated with `<exception>`, libc++ runtime support, and platform C++ ABI entry points.

## Risks
Exception APIs are ABI-sensitive and must work with exceptions enabled or disabled. Ownership of captured exceptions, handler state, and versioned namespace choices must stay compatible with the runtime.

## Test/Build Signals
Compile with exceptions enabled and disabled; run ABI and behavior tests for handlers, `exception_ptr`, nested rethrow, and terminate paths where applicable.
