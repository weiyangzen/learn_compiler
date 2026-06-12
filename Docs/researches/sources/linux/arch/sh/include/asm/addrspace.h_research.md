# Research: sources/linux/arch/sh/include/asm/addrspace.h

## Purpose
Architecture header for SuperH at `sources/linux/arch/sh/include/asm/addrspace.h`. It defines low-level CPU, memory-ordering, cache, or bit-manipulation interfaces that higher kernel layers compile against.

## Important APIs/Data Structures
- Key macros or constants: `__ASM_SH_ADDRSPACE_H`, `PXSEG(a)`, `P1SEGADDR(a)`, `P2SEGADDR(a)`, `P3SEGADDR(a)`, `P4SEGADDR(a)`, `IS_29BIT(a)`, `P3_ADDR_MAX`.

## Control Flow
`addrspace.h` is mostly declarative. Control flow is supplied by whichever SH boot, build, or subsystem code includes the declarations and then executes the resulting callbacks or macros.

## Dependencies
- Included headers: `<cpu/addrspace.h>`.

## Integration Points
- This header is pulled in by higher-level kernel code and by neighboring SH headers, so its inline contracts must remain ABI-stable within the architecture.

## Risks
- Header changes propagate architecture-wide; incorrect inline assembly or macro semantics can break many translation units at once.

## Test/Build Signals
- These headers are exercised broadly by SH compilation. Compiler errors, asm constraint issues, or unexpected codegen changes are the main feedback channel.
