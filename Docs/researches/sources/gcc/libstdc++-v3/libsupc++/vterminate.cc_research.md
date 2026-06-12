# Research: sources/gcc/libstdc++-v3/libsupc++/vterminate.cc

## Purpose
Defines `__gnu_cxx::__verbose_terminate_handler`, a replacement terminate handler that prints diagnostics about the active exception before aborting.

## Important APIs/Data Structures
- `__verbose_terminate_handler()`: the only exported behavior in the file.
- `__cxa_current_exception_type()` and `__cxa_demangle(...)`: ABI helpers used to identify and format the thrown type.
- `std::exception::what()`: queried when the active exception derives from `std::exception`.
- A static `terminating` flag prevents recursive re-entry.

## Control Flow
The handler first rejects recursive entry and aborts immediately if it is already running. It then asks the ABI for the current exception type; if present, it prints the mangled or demangled type name, rethrows the active exception with `__throw_exception_again`, and catches `std::exception` to print `what()`. If there is no active exception, it emits a different message. All paths terminate with `abort()`.

## Dependencies
Guarded by `_GLIBCXX_HOSTED`, so it is only built for hosted targets. Uses `<cstdlib>`, `<exception>`, `<cxxabi.h>`, `<cstdio>`, and `bits/exception_defines.h`.

## Integration Points
This handler lives in namespace `__gnu_cxx` and is intended to be installed as a terminate handler by libstdc++ users or by library setup code that wants richer crash diagnostics than the default `std::terminate` path.

## Risks
The recursion guard is a single static boolean, so the logic assumes the terminate path is already fatal and does not try to recover thread-safe state. Diagnostic quality depends on ABI support for current exception discovery and demangling. The handler always aborts, so any misuse as a recoverable error hook is wrong.

## Test/Build Signals
The file is explicitly disabled for freestanding configurations via `_GLIBCXX_HOSTED`. The emitted messages and `std::exception` rethrow/catch path are the obvious externally testable signals for this implementation.
