# Research: sources/linux/lib/crc/riscv/crc-t10dif.h

## Purpose
Provides RISC-V Zbc dispatch for CRC-T10DIF.

## Important APIs/Data Structures
- Overrides `crc_t10dif_arch()`.
- Uses `crc16_msb_clmul()` with `crc16_msb_0x8bb7_consts`.

## Control Flow
`crc_t10dif_arch()` checks `riscv_has_extension_likely(RISCV_ISA_EXT_ZBC)`. When Zbc is present it computes the update through the carryless-multiply CRC16 MSB helper; otherwise it falls back to `crc_t10dif_generic()`.

## Dependencies
Depends on RISC-V hardware capability checks, alternative macros, and CLMUL helper declarations/constants.

## Integration Points
Included by `crc-t10dif-main.c` for RISC-V optimized builds, with `riscv/crc16_msb.c` providing the concrete helper.

## Risks
The selected constant set must match the T10DIF polynomial and MSB-first mapping. Zbc detection must be reliable because the helper emits Zbc instructions.

## Test/Build Signals
Build signal is RISC-V `CONFIG_CRC_T10DIF_ARCH` compiling and linking. Runtime signal is CRC-T10DIF KUnit passing on Zbc-capable and fallback systems.
