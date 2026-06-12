# Research: sources/linux/lib/crc/riscv/crc64.h

## Purpose
Provides RISC-V Zbc dispatch for CRC64 ECMA big-endian and CRC64 NVMe reflected variants.

## Important APIs/Data Structures
- Overrides `crc64_be_arch()` and `crc64_nvme_arch()`.
- Uses `crc64_msb_clmul()` with ECMA constants and `crc64_lsb_clmul()` with NVMe constants.

## Control Flow
Each dispatch checks for the Zbc extension. If available, it calls the matching CLMUL helper; otherwise it falls back to the generic CRC64 helper.

## Dependencies
Depends on RISC-V hardware capability checks, alternative macros, CLMUL declarations, and 64-bit build support.

## Integration Points
Included by `crc64-main.c` for RISC-V optimized CRC64 builds. Helper objects are selected by the Makefile only for RISC-V CRC64 architecture optimization.

## Risks
CRC64 CLMUL helpers are only declared under `CONFIG_64BIT`, so configuration and object selection must remain aligned. ECMA and NVMe bit orders use different helper families and constants.

## Test/Build Signals
Build signal is RV64 `CONFIG_CRC64_ARCH` compiling both CRC64 helper objects. Runtime signal is KUnit passing for CRC64 BE and CRC64 NVMe.
