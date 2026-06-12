# Research: sources/linux/arch/xtensa/include/asm/sysmem.h

## Purpose
- Declares the Xtensa early-memory initialization hooks used to transition from boot memblock state into runtime zones and boot memory structures.

## Important APIs/Data Structures
- `bootmem_init()` and `zones_init()`.

## Control Flow
- No local logic; it defines the prototypes expected by early architecture setup code.

## Dependencies
- Depends on `linux/memblock.h` because these hooks sit on the early memory-discovery path.

## Integration Points
- Implemented in Xtensa memory-setup code outside this subset and invoked during boot.

## Risks
- Prototype drift would break early boot rather than produce graceful runtime faults.

## Test/Build Signals
- Build signal is successful linkage of the boot-time memory init sequence.
