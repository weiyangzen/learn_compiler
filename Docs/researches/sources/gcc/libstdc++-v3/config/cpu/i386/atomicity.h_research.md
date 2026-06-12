# Research: sources/gcc/libstdc++-v3/config/cpu/i386/atomicity.h

## Purpose
Implements x86 i386-era atomic add helpers using an `xchg`-based spin lock rather than a direct fetch-add instruction.

## Important APIs/Data Structures
Defines `_Atomicity_lock<__inst>` with static `_Atomic_word` storage and exports `__exchange_and_add` and `__atomic_add` in `__gnu_cxx`.

## Control Flow
`__exchange_and_add` repeatedly executes `xchg{l}` against the static lock until it acquires the lock, reads and updates `*__mem`, clears the lock, and returns the previous value. `__atomic_add` forwards to `__exchange_and_add` and discards the result.

## Dependencies
Depends on `<ext/atomicity.h>` and GCC inline assembly support for i386 x86 syntax variants.

## Integration Points
Used on older x86 configurations where this spin-lock approach is the configured atomicity backend for libstdc++ internals such as reference counting.

## Risks
The implementation is simple but globally contended because all operations share a single static lock. It also relies on precise assembly constraints; any miscompilation would break atomicity silently.

## Test/Build Signals
Build signal: chosen for i386-target atomicity support. Test signal: thread-heavy shared ownership/reference-count tests on 32-bit x86 are the meaningful runtime validators.
