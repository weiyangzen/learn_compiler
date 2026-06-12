# Research: sources/linux/arch/sh/include/mach-common/mach/highlander.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define PA_NORFLASH_ADDR	0x00000000`.
- Macro `#define PA_NORFLASH_SIZE	0x04000000`.
- Macro `#define PA_BCR          0xa4000000      /* FPGA */`.
- Macro `#define PA_IRLMSK       (PA_BCR+0x0000) /* Interrupt Mask control */`.
- Macro `#define PA_IRLMON       (PA_BCR+0x0002) /* Interrupt Status control */`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Board support files under `arch/sh/boards` consume these constants and declarations.

## Integration Points
- Integrated by whatever SH code includes this header during build or boot.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.
