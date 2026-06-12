# Research: sources/linux/arch/sh/include/asm/atomic-irq.h

## Purpose
Architecture header for SuperH at `sources/linux/arch/sh/include/asm/atomic-irq.h`. It defines low-level CPU, memory-ordering, cache, or bit-manipulation interfaces that higher kernel layers compile against.

## Important APIs/Data Structures
- Key macros or constants: `__ASM_SH_ATOMIC_IRQ_H`, `ATOMIC_OP(op, c_op)`, `ATOMIC_OP_RETURN(op, c_op)`, `ATOMIC_FETCH_OP(op, c_op)`, `ATOMIC_OPS(op, c_op)`, `arch_atomic_add_return`, `arch_atomic_sub_return`, `arch_atomic_fetch_add`, ....

## Control Flow
`atomic-irq.h` is mostly declarative. Control flow is supplied by whichever SH boot, build, or subsystem code includes the declarations and then executes the resulting callbacks or macros.

## Dependencies
- Included headers: `<linux/irqflags.h>`.
- Observed subsystem dependencies: `IRQ core APIs`.

## Integration Points
- This header is pulled in by higher-level kernel code and by neighboring SH headers, so its inline contracts must remain ABI-stable within the architecture.

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- Header changes propagate architecture-wide; incorrect inline assembly or macro semantics can break many translation units at once.

## Test/Build Signals
- These headers are exercised broadly by SH compilation. Compiler errors, asm constraint issues, or unexpected codegen changes are the main feedback channel.
