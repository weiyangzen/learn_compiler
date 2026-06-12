# Research: sources/linux/lib/crc/arm/crc32.h

## Purpose
Defines ARM CRC32/CRC32C architecture dispatch for `crc32-main.c`.

## Important APIs/Data Structures
- Static keys `have_crc32` and `have_pmull` gate hardware paths.
- Declares ARM assembly functions for PMULL and ARMv8 CRC instruction paths.
- Overrides `crc32_le_arch()`, `crc32c_arch()`, `crc32_be_arch`, `crc32_mod_init_arch()`, and `crc32_optimizations_arch()`.

## Control Flow
Small or non-PMULL-eligible buffers use `crc32_le_scalar()` or `crc32c_scalar()`, which select ARMv8 CRC instructions when available or generic base code otherwise. Larger buffers with PMULL and usable SIMD are aligned to a 16-byte boundary, processed by PMULL assembly under `scoped_ksimd()`, then finished by the scalar path for any tail. Big-endian CRC32 is not optimized on ARM and maps to the base helper.

## Dependencies
Depends on ARM HWCAP/HWCAP2 feature bits, static branches, `may_use_simd()`, and symbols from `arm/crc32-core.S`.

## Integration Points
Included by `crc32-main.c` when ARM architecture CRC32 optimization is selected. It reports available CRC32 LE and CRC32C optimizations to callers through `crc32_optimizations()`.

## Risks
The PMULL length threshold and 16-byte alignment logic must avoid underflow and keep `p`/`len` synchronized. The function mixes instruction and SIMD paths, so context gating and feature detection must be precise.

## Test/Build Signals
Build signal is successful ARM optimized `crc32.o` linkage. Runtime signals are KUnit CRC32 LE and CRC32C results matching reference values, with benchmarks showing PMULL only for larger buffers.
