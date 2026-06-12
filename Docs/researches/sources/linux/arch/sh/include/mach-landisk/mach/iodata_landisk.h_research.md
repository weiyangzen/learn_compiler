# Research: sources/linux/arch/sh/include/mach-landisk/mach/iodata_landisk.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define PA_USB		0xa4000000	/* USB Controller M66590 */`.
- Macro `#define PA_ATARST	0xb0000000	/* ATA/FATA Access Control Register */`.
- Macro `#define PA_LED		0xb0000001	/* LED Control Register */`.
- Macro `#define PA_STATUS	0xb0000002	/* Switch Status Register */`.
- Macro `#define PA_SHUTDOWN	0xb0000003	/* Shutdown Control Register */`.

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
