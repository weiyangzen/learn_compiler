# Research: sources/linux/arch/arm/common/vlock.h

## Purpose
Defines the compact in-memory layout for the ARM voting lock used by MCPM assembly code.

## Important APIs/data structures
- `VLOCK_OWNER_OFFSET`, `VLOCK_VOTING_OFFSET`: byte offsets of the owner field and vote array.
- `VLOCK_VOTING_SIZE`, `VLOCK_SIZE`: total storage requirements, rounded to 4-byte units using `MAX_CPUS_PER_CLUSTER`.
- `VLOCK_OWNER_NONE`: unlocked owner value.

## Control flow
This header has no executable control flow. Its constants drive the load/store addressing and loop bounds in `vlock.S` and `mcpm_head.S`.

## Dependencies
Depends on `asm/mcpm.h` for `MAX_CPUS_PER_CLUSTER`, so lock size scales with the MCPM topology assumptions.

## Integration points
Consumed by `vlock.S` and included from `mcpm_head.S` to size the per-cluster `first_man_locks` array. It is part of the ABI between C-free low-level assembly routines.

## Risks
Changing these constants without updating assembly users would silently corrupt synchronization. The one-byte owner field and rounded vote area encode assumptions about CPU counts and alignment.

## Test/build signals
Build signal is successful constant expansion in assembly. The practical validation is that `vlock_trylock` scans the correct vote storage and `mcpm_head.S` allocates enough per-cluster space.
