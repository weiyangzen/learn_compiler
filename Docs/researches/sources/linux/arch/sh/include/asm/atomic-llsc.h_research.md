# Research: sources/linux/arch/sh/include/asm/atomic-llsc.h

## Purpose
Architecture header for SuperH at `sources/linux/arch/sh/include/asm/atomic-llsc.h`. It defines low-level CPU, memory-ordering, cache, or bit-manipulation interfaces that higher kernel layers compile against.

## Important APIs/Data Structures
- Key macros or constants: `__ASM_SH_ATOMIC_LLSC_H`, `ATOMIC_OP(op)`, `ATOMIC_OP_RETURN(op)`, `ATOMIC_FETCH_OP(op)`, `ATOMIC_OPS(op)`, `arch_atomic_add_return`, `arch_atomic_sub_return`, `arch_atomic_fetch_add`, ....

## Control Flow
`atomic-llsc.h` is mostly declarative. Control flow is supplied by whichever SH boot, build, or subsystem code includes the declarations and then executes the resulting callbacks or macros.

## Dependencies
- Dependencies are mostly implicit through architecture headers and generic kernel primitives.

## Integration Points
- This header is pulled in by higher-level kernel code and by neighboring SH headers, so its inline contracts must remain ABI-stable within the architecture.

## Risks
- Header changes propagate architecture-wide; incorrect inline assembly or macro semantics can break many translation units at once.

## Test/Build Signals
- These headers are exercised broadly by SH compilation. Compiler errors, asm constraint issues, or unexpected codegen changes are the main feedback channel.
