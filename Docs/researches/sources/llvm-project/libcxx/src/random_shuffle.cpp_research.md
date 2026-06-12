# Research: sources/llvm-project/libcxx/src/random_shuffle.cpp

## Purpose
This file implements libc++'s internal default random generator support for deprecated `std::random_shuffle`. It supplies `__rs_default` and `__rs_get()` used by algorithm code that needs a process-local generator.

## Important APIs/data structures
The main type is `__rs_default`, with static counter `unsigned __c_`, constructors, destructor, and `operator()()`. A static `mt19937 __rs_g` inside `operator()()` is the underlying generator. When threads are enabled, static mutex `__rs_mut` serializes access while active `__rs_default` handles exist.

## Control flow
Constructing a default generator locks the global mutex and sets the active count to one. Copy construction increments the count. Destruction decrements the count and unlocks the mutex when the last active copy is destroyed. Calling the function object returns the next value from the static `mt19937`. `__rs_get()` returns a new `__rs_default`.

## Dependencies
The file depends on `<algorithm>`, `<random>`, and thread mutex support when `_LIBCPP_HAS_THREADS` is enabled. ELF pthread link pragmas are emitted when configured.

## Integration points
The implementation backs legacy `random_shuffle` behavior in libc++ algorithm internals. It integrates with `mt19937` from `<random>` and libc++ thread support to avoid concurrent access to the static engine.

## Risks
The generator is deterministic because the static `mt19937` is default-constructed; this matches legacy behavior but is not suitable for security. The lock lifetime spans active function-object copies, so misuse or unexpected copies affect serialization. `__c_` is protected by the same mutex in threaded builds but not atomic in no-thread builds by design.

## Test/build signals
Signals include legacy `random_shuffle` tests, deterministic sequence checks where expected, threaded tests ensuring serialized generator access, no-thread builds, and ABI/symbol checks for `__rs_get` and `__rs_default` members.
