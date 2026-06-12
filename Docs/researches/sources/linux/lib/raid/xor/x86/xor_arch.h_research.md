# Research: sources/linux/lib/raid/xor/x86/xor_arch.h

## Purpose

Defines x86 XOR template selection across AVX, SSE, MMX, and generic fallbacks.

## Important APIs and Data Structures

- Declares x86 template objects `xor_block_pII_mmx`, `xor_block_p5_mmx`, `xor_block_sse`, `xor_block_sse_pf64`, and `xor_block_avx`.
- `arch_xor_init()` uses `boot_cpu_has()` and `IS_ENABLED(CONFIG_X86_64)`.

## Control Flow

- If AVX and OSXSAVE are present, it forces `avx`.
- Otherwise x86_64 or XMM registers SSE variants; MMX-only systems register MMX variants; systems without MMX register generic templates.

## Dependencies

- Depends on `<asm/cpufeature.h>`.
- Consumes x86 backend template symbols and generic templates.

## Integration Points

- Included by `xor-core.c` and by UML's `xor_arch.h`.
- Determines whether calibration runs across candidates or is bypassed by AVX forcing.

## Risks

- Forcing AVX depends on OS state support as well as CPU feature bits.
- Fallback policy must keep 32-bit non-MMX systems buildable and correct.

## Test and Build Signals

- Build signal is successful x86 builds across feature combinations.
- Runtime signal is expected boot log selection for AVX, SSE, MMX, or generic systems.
