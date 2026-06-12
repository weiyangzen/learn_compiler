# Research: sources/gcc/libstdc++-v3/libsupc++/eh_ptr.cc

## Purpose
Implements the runtime portion of `std::exception_ptr`, including reference counting, capture of the current exception, rethrow, and type queries backed by `__cxa_refcounted_exception` headers.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_exception, __cxa_dependent_exception, __cxa_refcounted_exception, __cxa_free_exception, __cxa_exception_type, __cxa_eh_globals, __cxa_get_globals, _Unwind_Reason_Code, and 7 more. Visible dependencies include <bits/c++config.h>, "eh_atomics.h", <exception>, <bits/exception_ptr.h>, "unwind-cxx.h", with important configuration macros such as _GLIBCXX_EH_PTR_COMPAT, _GLIBCXX_EH_PTR_RELOPS_COMPAT.

## Control Flow
Construction and copy increment the referenced exception header's atomic count, destruction decrements and frees on zero, `current_exception()` captures the active exception if it is compatible, and `rethrow_exception()` reconstructs propagation from the stored header. The implementation also exposes type queries and safe access to foreign/null states.

## Dependencies
Direct includes are <bits/c++config.h>, "eh_atomics.h", <exception>, <bits/exception_ptr.h>, "unwind-cxx.h". Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
Reference counting and foreign-exception handling are the main risks. A missed increment/decrement or incorrect assumption about header layout can cause double-free, leak, or rethrow of an invalid exception object.

## Test/Build Signals
Tests should cover copying and destroying `exception_ptr`, capturing current exceptions, rethrowing across threads, null state behavior, and nested exceptions retaining the original failure.
