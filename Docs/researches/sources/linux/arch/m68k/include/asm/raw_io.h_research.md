# Research: sources/linux/arch/m68k/include/asm/raw_io.h

## Purpose
Defines raw memory-mapped I/O accessors.

## Important APIs/Data Structures
- Call surface: `rom_out_8`, `rom_out_be16`, `rom_out_le16`
- Constants/macros: `_RAW_IO_H`, `in_8`, `in_be16`, `in_be32`, `in_le16`, `in_le32`, `out_8`, `out_be16`, `out_be32`, `out_le16`

## Control Flow
The header first pulls in `asm/byteorder.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `rom_out_8`, `rom_out_be16`, `rom_out_le16`.

## Dependencies
- Direct includes: `asm/byteorder.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/uapi/asm/byteorder.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `byteorder.h`.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
