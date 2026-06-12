# Research: sources/linux/lib/crc/arm/crc32-core.S

## Purpose
Implements ARM assembly kernels for accelerated CRC32 and CRC32C using ARMv8 CRC instructions and PMULL.

## Important APIs/Data Structures
- Provides `crc32_pmull_le()`, `crc32c_pmull_le()`, `crc32_armv8_le()`, and `crc32c_armv8_le()`.
- Uses vector folding constants and instruction-specific loops internal to the assembly file.

## Control Flow
The ARMv8 CRC entry points perform scalar instruction-based byte/word updates. The PMULL entry points handle larger aligned blocks using vector polynomial folding, leaving any alignment or tail selection to the C dispatch header.

## Dependencies
Depends on ARM assembler support, linkage macros, NEON/PMULL availability for vector paths, and ARMv8 CRC instruction availability for scalar accelerated paths.

## Integration Points
`arm/crc32.h` declares these functions and selects between them and generic table code. The Makefile links this file into `crc32.o` when ARM CRC32 architecture optimization is enabled.

## Risks
The assembly functions are called only after feature detection, so incorrect static-key gating can trigger undefined-instruction faults. Alignment assumptions and length types must stay consistent with the C header.

## Test/Build Signals
Build signals are successful ARM assembly and no unresolved CRC32 symbols. Runtime signals are CRC32 LE and CRC32C KUnit tests on CPUs with CRC and PMULL features.
