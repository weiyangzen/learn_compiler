# Research: sources/linux/arch/arm/lib/copy_to_user.S

## Purpose
- Implements low-level ARM assembly helpers where calling convention, exception fixup behavior, or instruction selection matter more than a C implementation.

## Important APIs/Data Structures
- Important entry points or macro-generated symbols include __copy_to_user_std, arm_copy_to_user.
- Instruction sequences vary with configuration guards such as CONFIG_CPU_USE_DOMAINS, CONFIG_THUMB2_KERNEL, CONFIG_CPU_SPECTRE.

## Control Flow
- Control flow is dominated by alignment checks, user-access exception fixups, and loops that return a residual byte count or error code rather than taking a generic page-fault path.

## Dependencies
- Assembly depends on helper macros and ABI declarations from linux/linkage.h, asm/assembler.h, asm/unwind.h, copy_template.S.

## Integration Points
- Linked into the ARM architecture support libraries and often exported later through `arch/arm/kernel/armksyms.c` for in-kernel consumers and modules.

## Risks
- The main risks are ABI breakage, incorrect exception fixup behavior, and architecture-specific instruction assumptions that only fail on certain CPUs or endianness modes.

## Test/Build Signals
- Build visibility comes from the public `ENTRY()` symbols __copy_to_user_std, arm_copy_to_user.
- Conditional assembly keyed by CONFIG_CPU_USE_DOMAINS, CONFIG_THUMB2_KERNEL, CONFIG_CPU_SPECTRE shows which CPU features or mitigations this helper must support.
