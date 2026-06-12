# Research: sources/linux/lib/crc/riscv/crc64_lsb.c

## Purpose
Instantiates the RISC-V CLMUL template for 64-bit reflected CRCs.

## Important APIs/Data Structures
- Sets `crc_t` to `u64`.
- Sets `LSB_CRC` to `1`.
- Defines `crc64_lsb_clmul()`.

## Control Flow
The helper calls the template-generated CLMUL engine with the supplied 64-bit reflected polynomial constants. It handles alignment and tail bytes through the common template logic.

## Dependencies
Depends on `crc-clmul.h`, `crc-clmul-template.h`, `CONFIG_64BIT`, and RISC-V Zbc.

## Integration Points
Used by `riscv/crc64.h` for CRC64 NVMe acceleration.

## Risks
The implementation assumes `u64` fits in `unsigned long`, so it is only suitable for 64-bit RISC-V builds. Calling it without Zbc support would execute unsupported instructions.

## Test/Build Signals
Build signal is RV64 optimized CRC64 compilation. Runtime signal is CRC64 NVMe KUnit success.
