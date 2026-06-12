# Research: sources/linux/lib/crc/riscv/crc32_lsb.c

## Purpose
Instantiates the RISC-V CLMUL template for 32-bit reflected CRCs.

## Important APIs/Data Structures
- Sets `crc_t` to `u32`.
- Sets `LSB_CRC` to `1`.
- Defines `crc32_lsb_clmul()`.

## Control Flow
The exported helper calls the template-generated CLMUL update routine with caller-supplied constants. It is used for CRC32 LE and CRC32C, with the dispatch header choosing the polynomial constants.

## Dependencies
Depends on `crc-clmul.h`, `crc-clmul-template.h`, and RISC-V Zbc instruction support.

## Integration Points
Used by `riscv/crc32.h` for reflected CRC32 and CRC32C acceleration.

## Risks
Because one function serves multiple reflected 32-bit polynomials, caller-supplied constants are part of the correctness contract. The function must not be invoked before Zbc feature gating.

## Test/Build Signals
Build signal is inclusion in RISC-V optimized `crc32.o`. Runtime signals are CRC32 LE and CRC32C KUnit success.
