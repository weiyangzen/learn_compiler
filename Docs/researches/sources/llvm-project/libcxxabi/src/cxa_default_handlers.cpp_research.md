# Research: sources/llvm-project/libcxxabi/src/cxa_default_handlers.cpp

## Purpose
Defines default terminate, unexpected, and new handlers plus the standard setter APIs backing global handler state.

## Important APIs/Data Structures
Data symbols are `__cxa_terminate_handler`, `__cxa_unexpected_handler`, and `__cxa_new_handler`. Functions include demangling terminate/unexpected handlers and `std::set_unexpected`, `std::set_terminate`, `std::set_new_handler`.

## Control Flow
Default terminate inspects current exception globals, determines whether an uncaught native/foreign exception exists, optionally demangles the type, includes `std::exception::what()` when catchable as `std::exception`, then aborts. Setter functions replace handler pointers atomically, using defaults for null unexpected/terminate handlers.

## Dependencies
Uses exception metadata from `cxa_exception.h`, type matching from `private_typeinfo.h`, atomics from libc++ internal `atomic_support`, and `__abort_message`.

## Integration Points
Handler globals are read by `cxa_handlers.cpp` and stored into thrown exception headers by `cxa_exception.cpp`.

## Risks
Terminate paths must be async/failure tolerant but call demangling unless disabled. The global `cause` string is mutable and shared. Silent/non-demangling build options change diagnostics.

## Test/Build Signals
Tests observe handler setter/getter behavior and terminate diagnostics. Build definitions `LIBCXXABI_SILENT_TERMINATE` and `LIBCXXABI_NON_DEMANGLING_TERMINATE` alter output.
