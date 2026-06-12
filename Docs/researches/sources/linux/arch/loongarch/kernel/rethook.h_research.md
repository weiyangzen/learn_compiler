# Research: sources/linux/arch/loongarch/kernel/rethook.h

## Purpose
Declares the LoongArch rethook trampoline callback and prepare hook used by the generic rethook implementation.

## Important APIs/data structures
- `arch_rethook_trampoline_callback(struct pt_regs *regs)`.
- `arch_rethook_prepare(struct rethook_node *rhn, struct pt_regs *regs, bool mcount)`.

## Control flow
- This header carries declarations only; implementation lives in `rethook.c` and `rethook_trampoline.S`.

## Dependencies
- Included by the local rethook implementation and any architecture glue needing the declarations.

## Integration points
- Small interface boundary between generic rethook code and LoongArch-specific implementation.

## Risks
- Signature drift between C and assembly/C consumers would be catastrophic because the interface is tiny and low level.

## Test/build signals
- Compile-time inclusion is the main signal; runtime behavior is determined by the implementation files.
