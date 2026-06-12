# Research: sources/linux/arch/arm/lib/call_with_stack.S

## Purpose
- Implements low-level ARM assembly helpers where calling convention, exception fixup behavior, or instruction selection matter more than a C implementation.

## Important APIs/Data Structures
- Important entry points or macro-generated symbols include call_with_stack.
- Instruction sequences vary with configuration guards such as CONFIG_UNWINDER_FRAME_POINTER, CONFIG_CC_IS_GCC.

## Control Flow
- Execution is a short register-level sequence specialized for this helper, often with separate fast paths for alignment, carry handling, endian handling, or architecture revision.

## Dependencies
- Assembly depends on helper macros and ABI declarations from linux/linkage.h, asm/assembler.h, asm/unwind.h.

## Integration Points
- Linked into the ARM architecture support libraries and often exported later through `arch/arm/kernel/armksyms.c` for in-kernel consumers and modules.

## Risks
- The main risks are ABI breakage, incorrect exception fixup behavior, and architecture-specific instruction assumptions that only fail on certain CPUs or endianness modes.

## Test/Build Signals
- Build visibility comes from the public `ENTRY()` symbols call_with_stack.
- Conditional assembly keyed by CONFIG_UNWINDER_FRAME_POINTER, CONFIG_CC_IS_GCC shows which CPU features or mitigations this helper must support.
