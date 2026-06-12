# Research: sources/linux/lib/raid/xor/powerpc/xor_arch.h

## Purpose

Defines PowerPC XOR registration, including optional Altivec acceleration.

## Important APIs and Data Structures

- Declares `xor_block_altivec`.
- `arch_xor_init()` registers generic templates and conditionally the Altivec template.

## Control Flow

- Generic 8/32-register variants are always registered.
- If `CONFIG_ALTIVEC` and `cpu_has_feature(CPU_FTR_ALTIVEC)` are true, Altivec becomes a benchmark candidate.

## Dependencies

- Depends on `<asm/cpu_has_feature.h>`.
- Consumes generic XOR templates from `xor_impl.h`.

## Integration Points

- Included by `xor-core.c` for PowerPC arch-specific initialization.
- Connects `xor_vmx_glue.c` into the generic XOR selection path.

## Risks

- Feature checks must match Altivec instruction availability or the kernel can fault.
- Leaving generic templates registered is important for calibration and fallback.

## Test and Build Signals

- Build signal is successful PowerPC compilation with and without `CONFIG_ALTIVEC`.
- Runtime signal is boot benchmark logs including `altivec` on capable CPUs.
