# Research: sources/linux/arch/arm/lib/delay-loop.S

## Purpose
- Implements low-level ARM assembly helpers where calling convention, exception fixup behavior, or instruction selection matter more than a C implementation.

## Important APIs/Data Structures
- Instruction sequences vary with configuration guards such as CONFIG_ARCH_RPC.

## Control Flow
- The helper spins in architecture-tuned loops and is dispatched by higher-level delay code through the `arm_delay_ops` function table.

## Dependencies
- Assembly depends on helper macros and ABI declarations from linux/linkage.h, linux/cfi_types.h, asm/assembler.h, asm/delay.h.

## Integration Points
- Used by adjacent ARM support code through direct symbol references or textual inclusion.

## Risks
- The main risks are ABI breakage, incorrect exception fixup behavior, and architecture-specific instruction assumptions that only fail on certain CPUs or endianness modes.

## Test/Build Signals
- Conditional assembly keyed by CONFIG_ARCH_RPC shows which CPU features or mitigations this helper must support.
