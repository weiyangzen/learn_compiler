# Research: sources/llvm-project/libcxx/include/__cxx03/__mutex/once_flag.h

## Purpose
Declares `std::once_flag` and `std::call_once` support for one-time initialization.

## Important APIs/Data Structures
`once_flag` stores an internal `_State_type` with `_Unset`, `_Pending`, and `_Complete` states. C++03 overloads of `call_once(once_flag&, Callable&)` and `call_once(once_flag&, const Callable&)` invoke a nullary callable once.

## Control Flow
`call_once` first performs an acquire load of the flag state; if complete, it returns immediately. Otherwise it wraps the callable in `__call_once_param`, passes that object and `__call_once_proxy` to the exported `__call_once` routine, and the proxy invokes the stored callable.

## Dependencies
Depends on `addressof`, `shared_ptr` for `__libcpp_acquire_load`, tuple/type-trait utility includes, forwarding/move support, `cstdint`, and the exported platform-backed `__call_once` implementation.

## Integration Points
Used by library lazy initialization and exposed through `<mutex>` for user one-time initialization patterns.

## Risks
Exception retry semantics and synchronization are critical. The callable package must remain valid for the duration of the platform callback, and no-thread builds need compatible behavior.

## Test/Build Signals
Build signals are availability of the exported `__call_once` symbol and successful state-type selection on normal and Microsoft ABI targets. Test signals include exactly-once execution under contention, retry after exception, const and non-const callable overloads, recursive/deadlock scenarios, and no data races around initialized state.
