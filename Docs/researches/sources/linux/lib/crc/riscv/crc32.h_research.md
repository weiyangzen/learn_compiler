# Research: sources/linux/lib/crc/riscv/crc32.h

## Purpose
Provides RISC-V Zbc dispatch for CRC32 LE, CRC32 BE, and CRC32C.

## Important APIs/Data Structures
- Overrides `crc32_le_arch()`, `crc32_be_arch()`, `crc32c_arch()`, and `crc32_optimizations_arch()`.
- Uses CLMUL helpers with CRC32 polynomial constants for reflected, non-reflected, and Castagnoli variants.

## Control Flow
Each update function checks for the Zbc extension. If present, it calls the matching CLMUL helper and constant set; otherwise it calls the generic base helper. Optimization reporting advertises all three CRC32 variants when Zbc is likely available.

## Dependencies
Depends on RISC-V hardware capability checks, alternative macros, and `crc-clmul.h`.

## Integration Points
Included by `crc32-main.c` for RISC-V optimized builds, with `crc32_lsb.c` and `crc32_msb.c` providing concrete helpers.

## Risks
The three CRC32 functions differ in polynomial and bit ordering, so the constant/function pairing must stay exact. Zbc dispatch must not be used on CPUs lacking the extension.

## Test/Build Signals
Build signal is RISC-V `CONFIG_CRC32_ARCH` compiling both LSB and MSB helper objects. Runtime signal is KUnit passing for CRC32 LE, CRC32 BE, and CRC32C.
