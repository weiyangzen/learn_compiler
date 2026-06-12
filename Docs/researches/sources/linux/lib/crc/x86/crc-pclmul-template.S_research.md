# Research: sources/linux/lib/crc/x86/crc-pclmul-template.S

## Purpose
Assembly macro template for x86 PCLMULQDQ/VPCLMULQDQ CRC folding functions.

## Important APIs/Data Structures
- Defines macros for conditional VEX encoding, vector broadcasts, data loading, vector folding, final folding, and function generation.
- `DEFINE_CRC_PCLMUL_FUNCS(prefix, bits, lsb)` emits SSE, AVX2, and AVX512 entry points for a CRC family.

## Control Flow
Generated functions load vector chunks, fold data with carryless multiply against precomputed constants, reduce accumulated lanes to the CRC width, and return the updated CRC. Macro parameters select width and reflected/MSB-first behavior, while vector-length parameters select SSE, AVX2, or AVX512 code generation.

## Dependencies
Depends on x86 assembler support, PCLMUL/VPCLMUL instruction availability, objtool annotations, and constants from `crc-pclmul-consts.h`.

## Integration Points
Included by small x86 wrapper assembly files for CRC16/T10DIF, CRC32, and CRC64. Dispatch headers choose among generated functions through static keys and static calls.

## Risks
This is a shared low-level template, so register, objtool, or reduction mistakes can affect several algorithms and CPU feature levels at once. AVX state use must align with kernel SIMD rules enforced by callers.

## Test/Build Signals
Build signals are successful assembly of all x86 PCLMUL wrapper files. Runtime signals are CRC KUnit success on systems with PCLMUL, VPCLMUL AVX2, and VPCLMUL AVX512 feature combinations.
