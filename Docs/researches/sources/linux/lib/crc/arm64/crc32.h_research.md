# Research: sources/linux/lib/crc/arm64/crc32.h

## Purpose
Defines arm64 architecture dispatch for CRC32, CRC32C, and big-endian CRC32.

## Important APIs/Data Structures
- Declares scalar and 4-way arm64 CRC32 assembly entry points.
- Uses `min_len = 1024` as the threshold for considering the 4-way PMULL path.
- Overrides `crc32_le_arch()`, `crc32c_arch()`, `crc32_be_arch()`, and `crc32_optimizations_arch()`.

## Control Flow
Each dispatch first checks `ARM64_HAS_CRC32`; without it, the generic base helper is used. Large buffers on PMULL-capable CPUs with usable SIMD enter the 4-way path under `scoped_ksimd()`, then the pointer advances over 64-byte-aligned processed data and any remainder is handled by the scalar hardware function. Small buffers use scalar hardware CRC instructions directly.

## Dependencies
Depends on arm64 alternatives, named CPU features, kernel SIMD helpers, and symbols from `arm64/crc32-core.S`.

## Integration Points
Included by `crc32-main.c` for arm64 optimized builds. Reports all three CRC32 optimization flags when hardware CRC32 is available.

## Risks
The 4-way path uses SIMD and must be gated by both PMULL feature presence and `may_use_simd()`. Length remainder logic must match the assembly block size or data can be skipped or processed twice.

## Test/Build Signals
Build signal is an arm64 `CONFIG_CRC32_ARCH` build. Runtime signals include KUnit passing for CRC32 LE, BE, and CRC32C plus benchmark improvement for buffers above the threshold.
