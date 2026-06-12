# Research: sources/linux/lib/raid/xor/powerpc/xor_vmx.h

## Purpose

Declares the PowerPC Altivec inner XOR dispatcher used by the glue wrapper.

## Important APIs and Data Structures

Prototype `xor_gen_altivec_inner(void *dest, void **srcs, unsigned int src_cnt, unsigned int bytes)`.

## Control Flow

- No runtime flow; this header describes the call boundary between state-management glue and vector implementation.
- The function internally dispatches source counts through `__DO_XOR_BLOCKS`.

## Dependencies

- Included by `xor_vmx.c` and `xor_vmx_glue.c`.
- Depends on the generic XOR signature.

## Integration Points

- Keeps Altivec implementation details out of the glue file.
- Documents that separation prevents vector instructions outside the enable/disable block.

## Risks

- Prototype drift breaks linkage or FPU-state safety.
- The header cannot by itself prevent direct unsafe calls.

## Test and Build Signals

- Build signal is successful cross-object linkage.
- Runtime signal is inherited from `xor_block_altivec` KUnit coverage.
