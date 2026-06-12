# Research: sources/linux/arch/arm/common/vlock.S

## Purpose
Implements a simple voting lock used by MCPM to elect a single “first man” CPU per cluster during setup/teardown coordination.

## Important APIs/data structures
- `ENTRY(vlock_trylock)` and `ENTRY(vlock_unlock)`: only public routines.
- `voting_begin` / `voting_end` macros: publish and clear a per-CPU vote byte with barriers and `sev`.
- Layout constants from `vlock.h`: owner byte and voting bitmap area.

## Control flow
`vlock_trylock` marks the caller as voting, checks whether the owner byte is free, and if so writes its own owner value. After clearing its vote, it waits for all other vote bytes/words to become zero, then reads back the owner and returns zero only if its vote won. If the owner was already nonzero, it clears its vote and returns nonzero immediately. `vlock_unlock` simply clears the owner byte, issues store/barrier ordering, and wakes waiters with `sev`.

## Dependencies
Depends on ARMv7 barrier/event instructions and on the memory layout defined in `vlock.h`. The comments require the lock storage to live in strongly ordered or device memory.

## Integration points
Used directly by `mcpm_head.S` for cluster first-man arbitration. It is a specialized primitive, not a general kernel lock, designed for MMU-off low-level code.

## Risks
Correctness depends on the special memory-type assumption; placing the structure in normal cacheable memory would invalidate the reduced-barrier design. Return semantics are inverted compared with common Linux lock APIs: zero means success. The owner encoding is byte-based and assumes small cluster-local CPU indices.

## Test/build signals
Build signal is assembly export of the two routines. Runtime evidence is successful MCPM first-man coordination; failure would appear as hangs or duplicate cluster setup.
