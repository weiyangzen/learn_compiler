# Research: sources/linux/include/linux/delayed_call.h

## Purpose
`delayed_call.h` provides a tiny closure-like helper for storing a deferred callback and a single argument.

## Important APIs/data structures
`struct delayed_call` contains `void (*fn)(void *)` and `void *arg`. `DEFINE_DELAYED_CALL(name)` creates an empty call. `set_delayed_call()` sets the callback and argument, `do_delayed_call()` invokes it if present, and `clear_delayed_call()` clears the function pointer.

## Control flow
Code initializes a delayed call, optionally records cleanup or follow-up work through `set_delayed_call()`, and later invokes it once or conditionally through `do_delayed_call()`. Clearing prevents future invocation.

## Dependencies
The header is standalone and depends only on basic C function-pointer semantics.

## Integration points
It is useful for APIs that need to return a deferred release action without introducing a full work item, callback object, or type-specific closure.

## Risks
There is no type checking for the argument beyond `void *`, no ownership tracking, and no automatic single-shot clearing after invocation. Callers must ensure the argument remains valid until `do_delayed_call()` or `clear_delayed_call()`.

## Test/build signals
Build signal is users compiling with the helper macros and inline functions. Runtime signal is that delayed cleanup paths execute exactly when expected and tolerate unset calls.
