# Research: sources/linux/lib/crc/powerpc/crc-vpmsum-template.S

## Purpose
Shared PowerPC VMX assembly template for vector polynomial-sum CRC implementations.

## Important APIs/Data Structures
- Parameterized by includer macros such as `CRC_FUNCTION_NAME` and optional `REFLECT`.
- Defines VMX register aliases for offsets, constants, byte-swap masks, and zero vectors.
- Uses `MAX_SIZE` to bound chunk processing.

## Control Flow
The template emits a complete vectorized CRC function for the includer. It loads aligned data into VMX registers, optionally byte-swaps input, folds blocks with vector polynomial operations, and reduces the accumulated state to the CRC result expected by the wrapper variant.

## Dependencies
Depends on PowerPC assembler headers, VMX/Altivec instruction support, constants supplied in the template, and wrapper files that define the function name and reflected mode.

## Integration Points
Included by `crc32c-vpmsum_asm.S` for CRC32C and by `crct10dif-vpmsum_asm.S` for CRC-T10DIF. C dispatch headers call the generated symbols only after feature and SIMD-context checks.

## Risks
Template changes affect multiple CRC algorithms at once. Macro parameters must correctly select reflected vs non-reflected behavior, or one variant can silently compute the wrong polynomial mapping.

## Test/Build Signals
Build signal is both PowerPC wrapper assembly files assembling successfully. Runtime signals are CRC32C and CRC-T10DIF KUnit reference tests on vector-crypto hardware.
