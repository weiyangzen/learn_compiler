# Research: sources/linux/arch/m68k/include/asm/sun3xprom.h

## Purpose
Defines Sun-3 platform-specific MMU or hardware constants.

## Important APIs/Data Structures
- Call surface: `void`, `int`, `sun3x_reboot`, `sun3x_abort`, `sun3x_prom_init`, `sun3x_prom_ptov`
- Constants/macros: `SUN3X_PROM_H`, `SUN3X_IOMMU`, `SUN3X_ENAREG`, `SUN3X_INTREG`, `SUN3X_DIAGREG`, `SUN3X_ZS1`, `SUN3X_ZS2`, `SUN3X_LANCE`, `SUN3X_EEPROM`, `SUN3X_IDPROM`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `void`, `int`, `sun3x_reboot`, `sun3x_abort`, `sun3x_prom_init`.

## Dependencies
- External linkage points referenced or exported here include `void`, `int`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
