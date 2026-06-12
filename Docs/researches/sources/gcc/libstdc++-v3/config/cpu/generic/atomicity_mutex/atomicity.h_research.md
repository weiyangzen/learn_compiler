# Research: sources/gcc/libstdc++-v3/config/cpu/generic/atomicity_mutex/atomicity.h

## Purpose
Provides a fallback atomicity implementation for targets without native/builtin atomics by serializing updates through a process-local mutex.

## Important APIs/Data Structures
Defines an internal `get_atomic_mutex()` accessor returning a function-local static `__gnu_cxx::__mutex`, plus `__exchange_and_add` and `__atomic_add` in namespace `__gnu_cxx`.

## Control Flow
`get_atomic_mutex()` lazily constructs a static mutex. `__exchange_and_add` acquires a `__scoped_lock`, strips the meaningless `volatile` qualifier with `const_cast`, and delegates to `__exchange_and_add_single`; `__atomic_add` just forwards to `__exchange_and_add`.

## Dependencies
Depends on `<ext/atomicity.h>` for the single-thread helper and `<ext/concurrence.h>` for `__mutex` and `__scoped_lock`.

## Integration Points
Selected by configure for targets lacking real atomics. It preserves correct libstdc++ reference counting semantics at the cost of global lock contention.

## Risks
This is correct but slow under contention because all updates share one mutex. It also assumes static local initialization of the mutex is safe in the target environment; if thread support or initialization ordering is broken, the fallback fails broadly.

## Test/Build Signals
Build signal: used when configure cannot enable target or builtin atomics. Test signal: concurrency regression tests should still pass functionally, but performance-sensitive tests would expose the serialization cost.
