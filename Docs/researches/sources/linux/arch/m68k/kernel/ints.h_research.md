# Research: sources/linux/arch/m68k/kernel/ints.h

## Purpose
This header exposes the bad-interrupt entry point shared between assembly/vector code and the C interrupt layer.

## Important APIs/data structures
Its only declaration is `asmlinkage void handle_badint(struct pt_regs *regs);`. The forward declaration of `struct pt_regs` keeps the header lightweight.

## Control flow
There is no executable logic here. Control reaches `handle_badint()` from vector-table entries that intentionally point at the unexpected-interrupt handler.

## Dependencies
It depends on `<linux/linkage.h>` for `asmlinkage` and on the architecture definition of `struct pt_regs` supplied elsewhere.

## Integration points
`ints.c` provides the implementation. Assembly stubs and vector initialization code can include this header to reference the symbol without pulling in heavier register definitions.

## Risks
Because this is a narrow ABI surface between assembly and C, signature drift would be serious. A mismatch in calling convention or frame expectations would break unexpected-interrupt handling in hard-to-debug ways.

## Test/build signals
The main build signal is successful linkage between assembly users and `ints.c`. Runtime signal is that spurious interrupts increment `irq_err_count` and log the vector cleanly instead of crashing.
