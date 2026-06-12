# Research: sources/linux/lib/crc/arm64/crc64.h

## Purpose
Provides arm64 CRC64 dispatch, optimizing CRC64 NVMe with PMULL while leaving CRC64 ECMA big-endian on the generic path.

## Important APIs/Data Structures
- Declares `crc64_nvme_arm64_c()`.
- Defines `crc64_be_arch` as `crc64_be_generic`.
- Overrides `crc64_nvme_arch()`.

## Control Flow
`crc64_nvme_arch()` uses the generic helper unless length is at least 128 bytes, PMULL is available, and SIMD may be used. Eligible input is rounded down to a 16-byte multiple and processed under `scoped_ksimd()` by `crc64_nvme_arm64_c()`, then the remaining tail is passed to `crc64_nvme_generic()`.

## Dependencies
Depends on arm64 CPU feature checks, kernel SIMD helpers, min/max and size helpers, and `arm64/crc64-neon-inner.c`.

## Integration Points
Included by `crc64-main.c` when arm64 CRC64 architecture optimization is selected. The Makefile links the NEON inner object and adjusts FPU compiler flags.

## Risks
Only NVMe CRC64 is accelerated here; callers must not infer ECMA acceleration from `CONFIG_CRC64_ARCH`. Tail handling depends on exact agreement between the header and inner implementation about 16-byte chunks.

## Test/Build Signals
Build signal is arm64 `CONFIG_CRC64_ARCH` compiling both main and NEON-inner objects. Runtime signal is CRC64 NVMe KUnit success with generic tail coverage.
