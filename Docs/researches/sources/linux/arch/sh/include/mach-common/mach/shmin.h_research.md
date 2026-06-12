# Research: sources/linux/arch/sh/include/mach-common/mach/shmin.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define SHMIN_IO_BASE 0xb0000000UL`.
- Macro `#define SHMIN_NE_IRQ IRQ2_IRQ`.
- Macro `#define SHMIN_NE_BASE 0x300`.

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
