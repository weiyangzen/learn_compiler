# Research: sources/linux/arch/sh/include/mach-x3proto/mach/ilsel.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Prototype or external symbol `int ilsel_enable(ilsel_source_t set);`.
- Prototype or external symbol `int ilsel_enable_fixed(ilsel_source_t set, unsigned int level);`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Board support files under `arch/sh/boards` consume these constants and declarations.

## Integration Points
- Declares cross-file symbols that board or CPU setup code must define.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.
