# Research: sources/linux/arch/sh/include/mach-migor/mach/migor.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define PORT_MSELCRA 0xa4050180`.
- Macro `#define PORT_MSELCRB 0xa4050182`.
- Macro `#define BSC_CS4BCR 0xfec10010`.
- Macro `#define BSC_CS6ABCR 0xfec1001c`.
- Macro `#define BSC_CS4WCR 0xfec10030`.
- Declaration `struct sh_mobile_lcdc_sys_bus_ops *sys_ops);`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Includes <video/sh_mobile_lcdc.h>
- Board support files under `arch/sh/boards` consume these constants and declarations.

## Integration Points
- Integrated by whatever SH code includes this header during build or boot.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.
