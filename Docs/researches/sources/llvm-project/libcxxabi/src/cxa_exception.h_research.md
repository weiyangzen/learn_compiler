# Research: sources/llvm-project/libcxxabi/src/cxa_exception.h

## Purpose
Defines internal exception header layouts and helper declarations for libc++abi's Itanium exception implementation.

## Important APIs/Data Structures
Declares exception class constants `kOurExceptionClass`, `kOurDependentExceptionClass`, mask `get_vendor_and_language`, helpers for class get/set/testing, `__cxa_exception`, `__cxa_dependent_exception`, `__cxa_eh_globals`, globals accessors, and dependent-exception allocation/free APIs.

## Control Flow
The header itself is declarative, but static assertions verify negative offsets and layout equivalence between primary and dependent exception records across LP64, Win64, ARM EHABI, and other targets.

## Dependencies
Includes `<exception>`, public `cxxabi.h`, and `unwind.h`. It uses pointer-authentication macros from the config header through `cxxabi.h`.

## Integration Points
Included by exception runtime, handlers, default terminate handler, storage, and AIX EH support. Its structs sit immediately before user exception objects and unwind headers.

## Risks
Any field reordering, alignment change, or static-assert relaxation can break binary exception ABI. Dependent exception layout must mirror primary exception layout at specific offsets.

## Test/Build Signals
Compile-time static assertions are the first signal. Runtime exception, catch, rethrow, and exception_ptr tests validate layout assumptions under actual unwinding.
