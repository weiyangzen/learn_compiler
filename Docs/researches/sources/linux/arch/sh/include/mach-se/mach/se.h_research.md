# Research: sources/linux/arch/sh/include/mach-se/mach/se.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define PA_ROM		0x00000000	/* EPROM */`.
- Macro `#define PA_ROM_SIZE	0x00400000	/* EPROM size 4M byte */`.
- Macro `#define PA_FROM		0x01000000	/* EPROM */`.
- Macro `#define PA_FROM_SIZE	0x00400000	/* EPROM size 4M byte */`.
- Macro `#define PA_EXT1		0x04000000`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Includes <linux/sh_intc.h>
- Includes <asm/io_generic.h>
- Board support files under `arch/sh/boards` consume these constants and declarations.

## Integration Points
- Integrated by whatever SH code includes this header during build or boot.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.
