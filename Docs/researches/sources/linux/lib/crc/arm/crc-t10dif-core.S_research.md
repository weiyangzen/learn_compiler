# Research: sources/linux/lib/crc/arm/crc-t10dif-core.S

## Purpose
Implements ARM 32-bit NEON/PMULL assembly kernels for accelerated CRC-T10DIF.

## Important APIs/Data Structures
- Provides `crc_t10dif_pmull64()` and `crc_t10dif_pmull8()` entry points declared by `arm/crc-t10dif.h`.
- Contains internal folding/reduction logic and a local PMULL helper path for processing 16-byte chunks.

## Control Flow
The assembly processes input in vector-sized blocks, folds partial products using polynomial multiplication, and reduces the accumulated value to a 16-bit T10DIF CRC. The `pmull64` entry returns the CRC directly when crypto PMULL is available; the `pmull8` entry writes an intermediate 16-byte buffer that the C header finishes through the generic CRC routine.

## Dependencies
Depends on ARM assembler headers, NEON register availability, PMULL/Crypto Extensions, and caller-side `scoped_ksimd()` protection.

## Integration Points
Built into `crc-t10dif.o` for ARM when `CONFIG_CRC_T10DIF_ARCH` is enabled. The dispatch decision lives in `arm/crc-t10dif.h`, which calls these symbols only when hardware capability static keys and SIMD context allow it.

## Risks
Assembly must preserve calling convention and kernel SIMD rules. Tail handling, endian handling, and polynomial reduction must exactly match `crc_t10dif_generic()` or data-integrity checks fail.

## Test/Build Signals
Build signals are successful ARM assembly and linkage of the declared entry points. Runtime signals are CRC-T10DIF KUnit reference tests on systems with NEON and PMULL, including interrupt-context checks that should fall back when SIMD is unavailable.
