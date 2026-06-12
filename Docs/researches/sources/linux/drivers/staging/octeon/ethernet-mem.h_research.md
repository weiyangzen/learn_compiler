# Research: sources/linux/drivers/staging/octeon/ethernet-mem.h

## Purpose
Declares Octeon FPA pool fill and drain helpers.

## Important APIs/Data Structures
`cvm_oct_mem_fill_fpa(int pool, int size, int elements)` and `cvm_oct_mem_empty_fpa(int pool, int size, int elements)` are the public memory-pool functions.

## Control Flow
No runtime flow. Callers use the declarations to populate hardware pools at initialization/refill time and drain them during shutdown.

## Dependencies
Depends on the implementation in `ethernet-mem.c` and on callers passing CVMX pool ids, buffer sizes, and expected element counts consistently.

## Integration Points
Included by `ethernet.c`, `ethernet-rx.h`, and `ethernet-mem.c`.

## Risks
The API does not encode ownership or pool type, so misuse can free skb-backed packet pools with raw-memory expectations if implementation logic changes.

## Test/Build Signals
Compile should link callers against `ethernet-mem.o`; runtime pool refill and remove should complete without FPA underflow warnings.
