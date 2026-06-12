# Research: sources/llvm-project/libcxxabi/src/cxa_exception.cpp

## Purpose
Implements the Itanium C++ exception runtime: allocation, throwing, catching, rethrowing, exception_ptr support, reference counting, cleanup, and uncaught-exception counters.

## Important APIs/Data Structures
Uses `__cxa_exception`, `__cxa_dependent_exception`, `_Unwind_Exception`, exception class constants, per-thread `__cxa_eh_globals`, and helpers for converting between thrown object, exception header, and unwind header. Exports many `__cxa_*` functions declared in `cxxabi.h`.

## Control Flow
Throwing allocates/initializes the exception header, stores handlers/type/destructor, increments uncaught count, and calls `_Unwind_RaiseException`. Catching pushes native exceptions to the caught stack and decrements uncaught count. Ending catches decrements handler/ref counts and destroys primary/dependent exceptions when appropriate. Rethrow marks handler counts and restarts unwinding. Exception_ptr APIs increment/decrement atomic reference counts and throw dependent exceptions.

## Dependencies
Depends on unwind APIs, fallback aligned allocation, atomic support, handler globals, ASan no-return hook, and ARM EHABI/SJLJ platform branches.

## Integration Points
Compiler-generated exception code, libc++ `exception_ptr`, terminate handling, and personalities all use these functions.

## Risks
Header layout and refcount semantics are ABI-critical. Foreign exception handling is intentionally limited. Atomic decrement relies on libc++ atomic helper return semantics. Many paths terminate on unwind anomalies.

## Test/Build Signals
Exception conformance tests, exception_ptr tests, sanitizer runs, and platform unwind tests validate behavior. Failures are often aborts, leaks, double frees, or incorrect uncaught counts.
