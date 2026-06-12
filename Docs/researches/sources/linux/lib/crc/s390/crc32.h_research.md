# Research: sources/linux/lib/crc/s390/crc32.h

## Purpose
Provides s390 architecture dispatch for CRC32 LE, CRC32 BE, and CRC32C using vector extension helpers.

## Important APIs/Data Structures
- Defines `VX_MIN_LEN`, `VX_ALIGNMENT`, and `VX_ALIGN_MASK`.
- Uses macro `DEFINE_CRC32_VX()` to generate dispatch functions for the three variants.
- Overrides `crc32_optimizations_arch()`.

## Control Flow
Generated dispatch checks for vector facility availability and minimum length, aligns input to a 16-byte boundary through the software helper, processes the aligned body with the VX helper, and finishes the tail in software. Optimization reporting advertises all three variants when the vector facility is available.

## Dependencies
Depends on s390 CPU feature checks, FPU/vector context helpers, `crc32-vx.h`, and generic software helpers from `crc32-main.c`.

## Integration Points
Included by `crc32-main.c` for s390 optimized builds; the Makefile links both LE and BE VX implementation files.

## Risks
The macro hides three generated functions, so a dispatch bug can affect multiple CRC variants. Vector context handling and 16-byte alignment rules must match the VX implementations.

## Test/Build Signals
Build signal is s390 `CONFIG_CRC32_ARCH` compilation. Runtime signal is KUnit success for CRC32 LE, CRC32 BE, and CRC32C on vector-capable hardware.
