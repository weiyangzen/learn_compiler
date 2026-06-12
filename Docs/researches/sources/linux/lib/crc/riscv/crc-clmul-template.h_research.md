# Research: sources/linux/lib/crc/riscv/crc-clmul-template.h

## Purpose
Template for generating RISC-V Zbc scalar carryless-multiply CRC update functions.

## Important APIs/Data Structures
- Requires includers to define `crc_t` and `LSB_CRC`.
- Provides inline wrappers for `clmul`, `clmulh`, and `clmulr` instructions.
- Uses `struct crc_clmul_consts` for Barrett reduction constants.

## Control Flow
The generated code aligns the input to `unsigned long`, handles partial prefixes and suffixes with `crc_clmul_update_partial()`, folds long-sized words with carryless multiply, and reduces intermediate polynomial values using Barrett reduction. LSB-first and MSB-first behavior is selected by `LSB_CRC`, changing byte loading, CRC placement, and reduction operations.

## Dependencies
Depends on RISC-V Zbc instruction availability, byteorder helpers, min/max helpers, and constants supplied by `crc-clmul-consts.h`.

## Integration Points
Included by `crc16_msb.c`, `crc32_lsb.c`, `crc32_msb.c`, `crc64_lsb.c`, and `crc64_msb.c` to generate concrete functions declared in `crc-clmul.h`.

## Risks
Template changes affect all RISC-V accelerated CRC widths and bit orders. The implementation assumes the CRC type fits in `unsigned long`, enforced by `BUILD_BUG_ON`; 64-bit CRC functions are therefore only declared under `CONFIG_64BIT`.

## Test/Build Signals
Build signals include RV32 and RV64 compilation of the appropriate instantiations. Runtime signals are KUnit CRC checks on Zbc hardware and fallback consistency when Zbc is absent.
