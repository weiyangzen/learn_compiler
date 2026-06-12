# Research: sources/linux/arch/m68k/include/asm/q40_master.h

## Purpose
Defines m68k architecture-specific constants, types, and inline helpers.

## Important APIs/Data Structures
- Constants/macros: `_Q40_MASTER_H`, `q40_master_addr`, `IIRQ_REG`, `EIRQ_REG`, `KEYCODE_REG`, `DISPLAY_CONTROL_REG`, `FRAME_CLEAR_REG`, `LED_REG`, `Q40_LED_ON`, `Q40_LED_OFF`

## Control Flow
The header first pulls in `asm/raw_io.h`, `asm/kmap.h`, `asm/q40ints.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `asm/raw_io.h`, `asm/kmap.h`, `asm/q40ints.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/raw_io.h`, `sources/linux/arch/m68k/include/asm/q40ints.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `raw_io.h`, `q40ints.h`.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
