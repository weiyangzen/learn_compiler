# Research: sources/linux/scripts/gen-crc-consts.py

## Purpose
`gen-crc-consts.py` emits C constants and tables for CRC implementations, including slice-by-N tables, RISC-V carryless-multiply constants, and x86 PCLMUL folding constants.

## Important APIs/Data Structures
Polynomial helpers include `xor()`, `clmul()`, `div()`, `reduce()`, and `bitreflect()`. `CrcVariant` stores bit width, bit order, printable name, and full generator polynomial. Generation entry points are `gen_slicebyN_tables()`, `gen_riscv_clmul_consts()`, and `gen_x86_pclmul_consts()`.

## Control Flow
The script expects two arguments: comma-separated constant types and comma-separated CRC variants. It prints SPDX and provenance headers, parses variants, then dispatches each requested constant type. Slice tables enumerate byte/table positions. RISC-V constants compute folding and Barrett reduction values for 32- or 64-bit long widths. x86 constants emit fold distances, shuffle tables, byte-swap masks for MSB-first CRCs, and Barrett constants.

## Dependencies
The script uses only Python standard library `sys`. Its generated C assumes Linux integer typedefs and attributes such as `u8`, `u64`, `__maybe_unused`, and `____cacheline_aligned`.

## Integration Points
Kernel build rules can invoke it to generate checked-in or generated CRC constant headers/source fragments for architecture-specific optimized CRC implementations.

## Risks
The arithmetic is compact but sensitive: bit order, reflected polynomials, and omitted top polynomial terms must match the caller's CRC convention. Invalid argument strings can raise assertions or `ValueError` after partial diagnostics.

## Test/Build Signals
Good validation compares generated constants against known CRC implementations and test vectors for each variant. Build checks should compile generated C for 32-bit and 64-bit configurations and both MSB/LSB variants.
