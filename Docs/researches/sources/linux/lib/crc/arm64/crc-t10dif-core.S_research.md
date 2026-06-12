# Research: sources/linux/lib/crc/arm64/crc-t10dif-core.S

## Purpose
Implements arm64 NEON/PMULL assembly kernels for accelerated CRC-T10DIF.

## Important APIs/Data Structures
- Provides `crc_t10dif_pmull_p8()` and `crc_t10dif_pmull_p64()`.
- Uses local helper `__pmull_p8_16x64` and vector folding/reduction routines.

## Control Flow
The P64 path processes data directly with PMULL polynomial multiplication and returns a 16-bit CRC. The P8 path produces a 16-byte folded intermediate buffer for the C dispatch layer to finish through the generic table routine. Both are entered only from the arm64 header after feature and SIMD-context checks.

## Dependencies
Depends on arm64 assembler/linkage macros, ASIMD/PMULL CPU features, and kernel SIMD save/restore performed by the caller.

## Integration Points
Linked into `crc-t10dif.o` for arm64 optimized builds and declared by `arm64/crc-t10dif.h`.

## Risks
Any mismatch between assembly reduction and generic T10DIF polynomial semantics causes silent checksum errors. The assembly is sensitive to calling convention, vector register state, and tail-length handling.

## Test/Build Signals
Build signal is successful arm64 assembly and linkage. Runtime signal is CRC-T10DIF KUnit success on ASIMD and PMULL-capable systems.
