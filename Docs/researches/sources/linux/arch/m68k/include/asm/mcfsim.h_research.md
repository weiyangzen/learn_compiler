# Research: sources/linux/arch/m68k/include/asm/mcfsim.h

## Purpose
Defines ColdFire platform register and bitfield constants.

## Important APIs/Data Structures
- Constants/macros: `mcfsim_h`

## Control Flow
The header first pulls in `asm/m5206sim.h`, `asm/mcfintc.h`, `asm/m520xsim.h`, `asm/m523xsim.h`, `asm/m525xsim.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `asm/m5206sim.h`, `asm/mcfintc.h`, `asm/m520xsim.h`, `asm/m523xsim.h`, `asm/m525xsim.h`, `asm/m527xsim.h`, `asm/m5272sim.h`, `asm/m528xsim.h`, `asm/m5307sim.h`, `asm/m53xxsim.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/mcfintc.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `mcfintc.h`.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
