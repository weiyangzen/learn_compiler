# Research: sources/linux/arch/sh/include/mach-common/mach/hp6xx.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define HP680_BTN_IRQ		evt2irq(0x600)	/* IRQ0_IRQ */`.
- Macro `#define HP680_TS_IRQ		evt2irq(0x660)	/* IRQ3_IRQ */`.
- Macro `#define HP680_HD64461_IRQ	evt2irq(0x680)	/* IRQ4_IRQ */`.
- Macro `#define PGDR_OPENED		0x01`.
- Macro `#define PGDR_MAIN_BATTERY_OUT	0x04`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Includes <linux/sh_intc.h>
- Includes <asm/hd64461.h>
- Includes <asm/io.h>
- Board support files under `arch/sh/boards` consume these constants and declarations.

## Integration Points
- Integrated by whatever SH code includes this header during build or boot.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.
