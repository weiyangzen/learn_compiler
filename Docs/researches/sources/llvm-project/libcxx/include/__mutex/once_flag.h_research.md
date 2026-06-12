# Research: sources/llvm-project/libcxx/include/__mutex/once_flag.h

## Purpose

Implements the public `std::once_flag` state object and template front-end for `std::call_once`.

## Important APIs/data structures

Important APIs are `once_flag`, `call_once(once_flag&, Callable&&, Args&&...)`, overloads for callable lvalue references, internal `__call_once_param`, and exported `__call_once` that operates on the flag state and erased callable pointer.

## Control flow

`call_once` first performs an acquire load of the flag state and returns immediately when complete. Otherwise it wraps the callable and arguments in `__call_once_param`, then calls the exported runtime function with an invoke thunk. The runtime function is responsible for synchronization, setting running/complete states, and retrying if invocation throws.

## Dependencies

Depends on tuple/invoke utilities, forwarding, exception support, atomic support from thread primitives, and `system_error` for runtime failures.

## Integration points

Exposed through `<mutex>` and used by code that needs one-time initialization. It bridges template callables to a non-template ABI function for shared synchronization logic.

## Risks

Exception behavior is subtle: failed invocations must leave the flag retryable. Memory ordering must publish initialized data to all threads. Callable lifetime through tuple storage and erased pointer invocation must remain valid during the runtime call.

## Test/build signals

Build signals include call-once template tests for lvalues, const lvalues, rvalues, and argument forwarding. Runtime signals include exactly-once execution under concurrency, retry after throwing callable, and acquire/release visibility tests.
