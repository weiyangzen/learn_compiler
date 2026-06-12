# Research: sources/gcc/libgomp/config/gcn/doacross.h

## Purpose
This header implements the GCN-specific spinning primitive used by OpenMP doacross synchronization.

## Important APIs/Data Structures
The important inlines are `cpu_relax` and `doacross_spin(unsigned long *addr, unsigned long expected, unsigned long cur)`.

## Control Flow
`doacross_spin` repeatedly issues `s_sleep 1` through `cpu_relax`, then reloads the watched memory location until the observed value exceeds the expected threshold. A dummy inline asm on `addr` prevents the compiler from making invalid object-bounds assumptions.

## Dependencies
It depends on `libgomp.h` and GCN ISA support for `s_sleep`.

## Integration Points
Generic doacross scheduling code includes this header to obtain a target-appropriate spin primitive on GCN.

## Risks
The loop is pure busy-wait with heuristic sleeping and no timeout. If the watched location is never advanced, threads spin indefinitely.

## Test/Build Signals
Signals include correct wakeup once the watched sequence number advances and successful compilation of the GCN-specific assembly path.
