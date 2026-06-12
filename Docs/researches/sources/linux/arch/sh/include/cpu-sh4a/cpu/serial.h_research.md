# Research: sources/linux/arch/sh/include/cpu-sh4a/cpu/serial.h

## Purpose
Describes CPU-family-local SH hardware state through register definitions, pin-function enumerations, ABI save areas, or helper declarations that other architecture code uses to program this processor variant.

## Important APIs/Data Structures
- Prototype or external symbol `extern struct plat_sci_port_ops sh7722_sci_port_ops;`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Other SH architecture code includes this header for register, ABI, or pin-function metadata.

## Integration Points
- Bridges machine code to the platform SCI port ops object exported by the SH7722 serial implementation.
- Declares cross-file symbols that board or CPU setup code must define.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.
