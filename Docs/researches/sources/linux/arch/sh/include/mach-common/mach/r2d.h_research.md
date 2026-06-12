# Research: sources/linux/arch/sh/include/mach-common/mach/r2d.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define PA_BCR		0xa4000000	/* FPGA */`.
- Macro `#define PA_IRLMON	0xa4000002	/* Interrupt Status control */`.
- Macro `#define PA_CFCTL	0xa4000004	/* CF Timing control */`.
- Macro `#define PA_CFPOW	0xa4000006	/* CF Power control */`.
- Macro `#define PA_DISPCTL	0xa4000008	/* Display Timing control */`.
- Prototype or external symbol `int rts7751r2d_irq_demux(int);`.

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
