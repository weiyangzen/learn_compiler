# Research: sources/llvm-project/libcxxabi/include/cxxabi.h

## Purpose
Declares the public Itanium C++ ABI runtime interface implemented by libc++abi.

## Important APIs/Data Structures
Declares exception allocation/throw/catch/rethrow APIs, auxiliary bad-cast/typeid/array-new functions, pure/deleted virtual handlers, static-local guard APIs, vector construction/destruction APIs, demangler API, exception_ptr support APIs, uncaught-exception counters, and Linux/Fuchsia `__cxa_thread_atexit`.

## Control Flow
The header is declarative. Preprocessor branches alter destructor function signatures for Wasm and guard variable pointer width for ARM-style guard ABI.

## Dependencies
Includes standard size/int headers and `__cxxabi_config.h`. It forward-declares `std::type_info` and `__cxa_exception`.

## Integration Points
Used by compilers' generated calls, libc++ headers/runtime, libcxxabi source files, and external users of `abi::__cxa_demangle`.

## Risks
This is ABI surface: signature, calling-convention, visibility, or namespace mistakes break binary compatibility. Some ABI functions are intentionally noted as not implemented by libc++abi, such as `__cxa_atexit`.

## Test/Build Signals
Compilation of C++ programs with exceptions, local statics, vector new/delete, and demangling validates these declarations against implementation symbols.
