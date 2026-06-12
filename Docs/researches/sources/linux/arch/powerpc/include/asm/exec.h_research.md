# Research: sources/linux/arch/powerpc/include/asm/exec.h

## Purpose
Declares the PowerPC stack-alignment helper used during exec setup.

## Important APIs/data structures
The single exported interface is `arch_align_stack(unsigned long sp)`.

## Control flow
There is no local implementation; exec code calls the external helper to transform a proposed stack pointer into an ABI-compliant aligned value.

## Dependencies
Self-contained declaration only.

## Integration points
Used by exec/binfmt code when constructing a new userspace stack on PowerPC.

## Risks
As a declaration-only header, the main risk is mismatching the implementation or failing to preserve PowerPC ABI alignment requirements.

## Test/build signals
Build signals are linkage of the implementation. Runtime confidence comes from successful process startup and correct userspace stack layout.
