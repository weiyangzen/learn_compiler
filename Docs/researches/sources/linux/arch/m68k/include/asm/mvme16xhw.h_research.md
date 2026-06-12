# Research: sources/linux/arch/m68k/include/asm/mvme16xhw.h

## Purpose
Defines MVME board hardware registers and addresses.

## Important APIs/Data Structures
- Call surface: `mvme16x_config`
- Constants/macros: `_M68K_MVME16xHW_H_`, `MVME_LPR_BASE`, `mvmelp`, `MVME_RTC_BASE`, `MVME_I596_BASE`, `MVME_SCC_A_ADDR`, `MVME_SCC_B_ADDR`, `MVME_SCC_PCLK`, `MVME162_IRQ_TYPE_PRIO`, `MVME167_IRQ_PRN`

## Control Flow
The header first pulls in `asm/irq.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `asm/irq.h`
- External linkage points referenced or exported here include `mvme16x_config`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
