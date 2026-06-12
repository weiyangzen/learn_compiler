# Research: sources/gcc/libstdc++-v3/config/cpu/sparc/atomicity.h

## Purpose
Implements SPARC-specific atomic add helpers, using lock-free compare-and-swap on 64-bit SPARC and a byte spin lock on 32-bit SPARC.

## Important APIs/Data Structures
Exports `__exchange_and_add` and `__atomic_add`, plus a 32-bit-only `_Atomicity_lock<__inst>` with static byte storage.

## Control Flow
On `__arch64__`, both functions run an inline assembly retry loop with `ldx`, `add`, and `casx` until the compare-and-swap succeeds. On 32-bit SPARC, they spin on `ldstub` against `_Atomicity_lock<0>::_S_atomicity_lock`, perform the add in the critical section, and release the lock with `stb %g0`.

## Dependencies
Depends on `<ext/atomicity.h>`, `_Atomic_word` sizing from the SPARC atomic-word header, and SPARC assembler support.

## Integration Points
Selected as the SPARC backend for libstdc++ low-level atomicity. It feeds shared reference counts and other internal counters.

## Risks
The backend mixes two quite different concurrency strategies across subtargets, so architecture detection must be right. The 32-bit path has global lock contention; the 64-bit path depends on precise CAS loop correctness and memory operand constraints.

## Test/Build Signals
Build signal: SPARC-only backend. Test signal: thread-safety tests on both 32-bit and 64-bit SPARC configurations are needed to exercise both code paths.
