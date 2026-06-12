# Research: sources/linux/lib/crc/powerpc/crct10dif-vpmsum_asm.S

## Purpose
Instantiates the PowerPC VPMSUM template as the CRC-T10DIF vector implementation.

## Important APIs/Data Structures
- Defines `CRC_FUNCTION_NAME` as `__crct10dif_vpmsum`.
- Includes `crc-vpmsum-template.S` without `REFLECT`, selecting the non-reflected T10DIF mapping.

## Control Flow
The wrapper expands the shared template into a complete `__crct10dif_vpmsum()` function. The C dispatch layer handles alignment and tail processing, while the generated assembly processes the aligned vector body.

## Dependencies
Depends on `crc-vpmsum-template.S`, PowerPC VMX/crypto support, and SIMD gating in `powerpc/crc-t10dif.h`.

## Integration Points
Linked into `crc-t10dif.o` for PowerPC optimized builds and called by `crc_t10dif_arch()` on eligible buffers.

## Risks
Because this uses the same template as CRC32C with different macro state, accidental reflected-mode leakage would break T10DIF semantics. Assembly template changes must be validated against both PowerPC CRC variants.

## Test/Build Signals
Build signal is successful generation of `__crct10dif_vpmsum`. Runtime signal is CRC-T10DIF KUnit success on vector-crypto PowerPC systems.
