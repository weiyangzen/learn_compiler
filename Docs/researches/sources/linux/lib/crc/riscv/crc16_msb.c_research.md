# Research: sources/linux/lib/crc/riscv/crc16_msb.c

## Purpose
Instantiates the RISC-V CLMUL template for 16-bit MSB-first CRCs such as CRC-T10DIF.

## Important APIs/Data Structures
- Sets `crc_t` to `u16`.
- Sets `LSB_CRC` to `0`.
- Defines `crc16_msb_clmul()`.

## Control Flow
The function body delegates to the template-generated `crc_clmul()` routine with the supplied constants. The template handles alignment, partial bytes, long-word folding, and Barrett reduction for MSB-first CRC semantics.

## Dependencies
Depends on `crc-clmul.h`, `crc-clmul-template.h`, RISC-V Zbc instructions, and dispatch-side extension checks.

## Integration Points
Called by `riscv/crc-t10dif.h` to accelerate CRC-T10DIF when Zbc is available.

## Risks
This file emits Zbc instructions through inline assembly and must only be reached after feature gating. Any change to `LSB_CRC` would switch the bit-order semantics.

## Test/Build Signals
Build signal is successful compilation into `crc-t10dif.o` on RISC-V optimized builds. Runtime signal is CRC-T10DIF KUnit success.
