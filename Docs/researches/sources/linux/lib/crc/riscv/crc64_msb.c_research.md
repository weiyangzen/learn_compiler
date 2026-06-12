# Research: sources/linux/lib/crc/riscv/crc64_msb.c

## Purpose
Instantiates the RISC-V CLMUL template for 64-bit MSB-first CRCs.

## Important APIs/Data Structures
- Sets `crc_t` to `u64`.
- Sets `LSB_CRC` to `0`.
- Defines `crc64_msb_clmul()`.

## Control Flow
The helper delegates to the template-generated carryless-multiply update path using caller-supplied MSB-first constants. Alignment, long-word folding, partial byte handling, and reduction are shared with the other CLMUL instantiations.

## Dependencies
Depends on `crc-clmul.h`, `crc-clmul-template.h`, `CONFIG_64BIT`, and RISC-V Zbc.

## Integration Points
Used by `riscv/crc64.h` for CRC64 ECMA big-endian acceleration.

## Risks
MSB-first CRC64 uses different byte ordering and reduction constants from NVMe; mistakes may only appear in the BE variant. The helper must stay RV64-only.

## Test/Build Signals
Build signal is RV64 optimized CRC64 linkage. Runtime signal is CRC64 BE KUnit success.
