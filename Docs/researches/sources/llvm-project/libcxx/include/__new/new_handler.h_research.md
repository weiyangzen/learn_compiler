# Research: sources/llvm-project/libcxx/include/__new/new_handler.h

## Purpose

Declares the standard allocation failure handler API.

## Important APIs/data structures

Defines `new_handler` as `void (*)()`, plus exported `set_new_handler(new_handler)` and `get_new_handler()` functions.

## Control flow

The declarations expose runtime-managed global handler state. `set_new_handler` installs a handler and returns the previous one; allocation routines consult the current handler on failure in the implementation.

## Dependencies

Depends on libc++ configuration and exported ABI macros.

## Integration points

Used by global operator new implementations and user code that installs custom recovery or termination hooks for allocation failure.

## Risks

Handler state is process-global and must be thread-safe in implementation. Reentrant allocation or throwing handlers can produce subtle failure paths.

## Test/build signals

Build signals include `<new>` declaration tests. Runtime signals include setting, retrieving, restoring handlers, and observing handler invocation during controlled allocation failure tests.
