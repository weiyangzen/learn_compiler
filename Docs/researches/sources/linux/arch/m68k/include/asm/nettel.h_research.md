# Research: sources/linux/arch/m68k/include/asm/nettel.h

## Purpose
Defines m68k architecture-specific constants, types, and inline helpers.

## Important APIs/Data Structures
- Call surface: `readw`, `writew`, `ppdata`
- Constants/macros: `nettel_h`, `MCFPP_DCD1`, `MCFPP_DCD0`, `MCFPP_DTR1`, `MCFPP_DTR0`, `NETtel_LEDADDR`

## Control Flow
The header first pulls in `asm/coldfire.h`, `asm/mcfsim.h`, `asm/io.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `readw`, `writew`.

## Dependencies
- Direct includes: `asm/coldfire.h`, `asm/mcfsim.h`, `asm/io.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/mcfsim.h`
- External linkage points referenced or exported here include `ppdata`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `mcfsim.h`.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
