# Research: sources/linux/arch/arm/lib/getuser.S

## Purpose
- Implements low-level ARM assembly helpers where calling convention, exception fixup behavior, or instruction selection matter more than a C implementation.

## Important APIs/Data Structures
- Important entry points or macro-generated symbols include __get_user_1, __get_user_2, __get_user_4, __get_user_8, __get_user_32t_8, __get_user_64t_1, __get_user_64t_2, __get_user_64t_4.
- Instruction sequences vary with configuration guards such as CONFIG_CPU_USE_DOMAINS, CONFIG_THUMB2_KERNEL.

## Control Flow
- Control flow is dominated by alignment checks, user-access exception fixups, and loops that return a residual byte count or error code rather than taking a generic page-fault path.

## Dependencies
- Assembly depends on helper macros and ABI declarations from linux/linkage.h, asm/assembler.h, asm/errno.h, asm/domain.h.

## Integration Points
- Linked into the ARM architecture support libraries and often exported later through `arch/arm/kernel/armksyms.c` for in-kernel consumers and modules.

## Risks
- The main risks are ABI breakage, incorrect exception fixup behavior, and architecture-specific instruction assumptions that only fail on certain CPUs or endianness modes.

## Test/Build Signals
- Build visibility comes from the public `ENTRY()` symbols __get_user_1, __get_user_2, __get_user_4, __get_user_8, __get_user_32t_8, __get_user_64t_1, __get_user_64t_2, __get_user_64t_4.
- Conditional assembly keyed by CONFIG_CPU_USE_DOMAINS, CONFIG_THUMB2_KERNEL shows which CPU features or mitigations this helper must support.
