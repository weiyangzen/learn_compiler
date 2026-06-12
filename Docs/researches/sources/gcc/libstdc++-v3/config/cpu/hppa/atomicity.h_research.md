# Research: sources/gcc/libstdc++-v3/config/cpu/hppa/atomicity.h

## Purpose
Implements atomic reference-count style updates for PA-RISC using the architecture's `ldcw` lock instruction and a statically allocated spin lock.

## Important APIs/Data Structures
Defines templated `_Atomicity_lock<_Inst>` with aligned static storage, and implements `__gnu_cxx::__exchange_and_add` plus `__atomic_add` using inline assembly around `_Atomic_word` memory.

## Control Flow
A compile-time macro selects `ldcw,co` or `ldcw` depending on `_PA_RISC2_0`. Both exported functions spin in inline assembly until they acquire `_Atomicity_lock<0>::_S_atomicity_lock`, perform a plain load/add/store on `*__mem`, and then release the lock with `stw,ma`.

## Dependencies
Depends on `<bits/c++config.h>`, `<ext/atomicity.h>`, PA-RISC inline assembly support, and target linker behavior that lacks weak support on HP-UX SOM, which is why the lock is explicitly instantiated.

## Integration Points
Selected for hppa-targeted libstdc++ builds to back legacy reference counts and other low-level atomicity users.

## Risks
Correctness depends on the lock variable alignment and on the assembly loop matching hardware semantics. The implementation serializes all updates through a single lock instance and would perform poorly under heavy contention.

## Test/Build Signals
Build signal: hppa-only atomicity backend. Test signal: multithreaded reference-count tests and successful assembly/link on PA-RISC toolchains are the practical checks.
