# Research: sources/linux/arch/arm/lib/lib1funcs.S

## Purpose
- Implements low-level ARM assembly helpers where calling convention, exception fixup behavior, or instruction selection matter more than a C implementation.

## Important APIs/Data Structures
- Important entry points or macro-generated symbols include __udivsi3, __aeabi_uidiv, __umodsi3, __divsi3, __aeabi_idiv, __modsi3, __aeabi_uidivmod, __aeabi_idivmod.
- Instruction sequences vary with configuration guards such as CONFIG_ARM_PATCH_IDIV, CONFIG_AEABI.

## Control Flow
- Execution is a short register-level sequence specialized for this helper, often with separate fast paths for alignment, carry handling, endian handling, or architecture revision.

## Dependencies
- Assembly depends on helper macros and ABI declarations from linux/linkage.h, asm/assembler.h, asm/unwind.h.

## Integration Points
- Linked into the ARM architecture support libraries and often exported later through `arch/arm/kernel/armksyms.c` for in-kernel consumers and modules.

## Risks
- The main risks are ABI breakage, incorrect exception fixup behavior, and architecture-specific instruction assumptions that only fail on certain CPUs or endianness modes.

## Test/Build Signals
- Build visibility comes from the public `ENTRY()` symbols __udivsi3, __aeabi_uidiv, __umodsi3, __divsi3, __aeabi_idiv, __modsi3, __aeabi_uidivmod, __aeabi_idivmod.
- Conditional assembly keyed by CONFIG_ARM_PATCH_IDIV, CONFIG_AEABI shows which CPU features or mitigations this helper must support.
