# Research: sources/llvm-project/libcxxabi/src/cxa_noexception.cpp

## Purpose

`cxa_noexception.cpp` provides libc++abi stubs for builds where C++ exceptions are disabled. It preserves the ABI surface expected by libc++ and compiler-generated code while making any attempt to operate on a real exception object fail fast through `std::terminate()`.

The file also supplies dummy exception-class helpers so other libc++abi code can link in a no-exceptions configuration without depending on full exception metadata support.

## Important APIs/Data Structures

- `__cxa_increment_exception_refcount(void*)` and `__cxa_decrement_exception_refcount(void*)`: accept only `nullptr`; non-null values terminate.
- `__cxa_current_primary_exception()`: always returns `nullptr`.
- `__cxa_rethrow_primary_exception(void*)`: terminates for non-null input and otherwise does nothing.
- `__cxa_uncaught_exception()` and `__cxa_uncaught_exceptions()`: report no active exceptions.
- `__getExceptionClass(const _Unwind_Exception*)`, `__setExceptionClass(_Unwind_Exception*, uint64_t)`, and `__isOurExceptionClass(const _Unwind_Exception*)`: no-op or false-returning helpers for exception class handling.

The only referenced exception data structure is `_Unwind_Exception`, but this file deliberately does not inspect it.

## Control Flow

The exported `extern "C"` APIs are simple guard functions. Refcount operations and primary-exception rethrow check whether the input pointer is non-null; if so, they call `std::terminate()`. Query functions return neutral values immediately.

The exception-class helpers are outside the `extern "C"` block but still inside `__cxxabiv1`. They return fixed no-exception answers: class value `0`, no mutation, and `false` for ownership.

## Dependencies

- `cxxabi.h` declares the ABI-facing functions and unwind types.
- `<exception>` provides `std::terminate`.
- `cxa_exception.h` and `cxa_handlers.h` supply declarations used elsewhere in the exception subsystem and keep this stub aligned with the normal implementation.

## Integration Points

This file integrates with libc++ builds that compile out exception support but still need symbols such as `__cxa_current_primary_exception` for standard-library APIs like `std::exception_ptr`.

The dummy exception-class helpers satisfy call sites that query libc++abi exception ownership or class tags. In the no-exceptions build, those call sites must observe that no exception is owned by this runtime.

## Risks

- Any accidental non-null exception pointer in a no-exceptions build terminates the process rather than degrading gracefully.
- The dummy class helpers intentionally hide all exception identity; linking this file into a build that expects real unwinding behavior would break exception handling.
- Because the query functions always return no active exceptions, code paths that assume exception state is meaningful must not be compiled against this no-exception variant.

## Test/Build Signals

The source is gated by build configuration rather than runtime tests in this file. Useful signals are:

- Successful libc++abi no-exceptions builds link these symbols without the full exception implementation.
- Runtime tests for `std::exception_ptr`-like APIs in no-exceptions mode should observe null/no-exception behavior.
- Negative tests can verify that passing non-null exception pointers to the refcount or rethrow stubs terminates.
