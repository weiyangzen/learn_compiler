# Research: sources/linux/arch/arm/lib/backtrace.S

## Purpose
- Implements low-level ARM assembly helpers where calling convention, exception fixup behavior, or instruction selection matter more than a C implementation.

## Important APIs/Data Structures
- Important entry points or macro-generated symbols include c_backtrace.
- Instruction sequences vary with configuration guards such as CONFIG_CPU, CONFIG_FRAME_POINTER, CONFIG_PRINTK, CONFIG_IRQSTACKS.

## Control Flow
- The routine walks saved frame records, formats return addresses through `printk`, and stops when frame linkage becomes invalid or hits stack bounds.

## Dependencies
- Assembly depends on helper macros and ABI declarations from linux/kern_levels.h, linux/linkage.h, asm/assembler.h.

## Integration Points
- Linked into the ARM architecture support libraries and often exported later through `arch/arm/kernel/armksyms.c` for in-kernel consumers and modules.

## Risks
- The main risks are ABI breakage, incorrect exception fixup behavior, and architecture-specific instruction assumptions that only fail on certain CPUs or endianness modes.

## Test/Build Signals
- Build visibility comes from the public `ENTRY()` symbols c_backtrace.
- Conditional assembly keyed by CONFIG_CPU, CONFIG_FRAME_POINTER, CONFIG_PRINTK, CONFIG_IRQSTACKS shows which CPU features or mitigations this helper must support.
