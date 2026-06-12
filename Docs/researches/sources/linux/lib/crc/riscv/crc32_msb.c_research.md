# Research: sources/linux/lib/crc/riscv/crc32_msb.c

## Purpose
Instantiates the RISC-V CLMUL template for 32-bit MSB-first CRCs.

## Important APIs/Data Structures
- Sets `crc_t` to `u32`.
- Sets `LSB_CRC` to `0`.
- Defines `crc32_msb_clmul()`.

## Control Flow
The helper delegates to template-generated CLMUL code, using caller-provided constants to fold aligned words, handle partial data, and reduce to a 32-bit CRC.

## Dependencies
Depends on `crc-clmul.h`, `crc-clmul-template.h`, and RISC-V Zbc instructions.

## Integration Points
Called by `riscv/crc32.h` for big-endian CRC32 acceleration.

## Risks
MSB-first byte loading and CRC placement differ from the reflected helper; changing template parameters or constants can break only the BE path while LE still passes.

## Test/Build Signals
Build signal is RISC-V optimized CRC32 linkage. Runtime signal is CRC32 BE KUnit success.
