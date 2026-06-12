# Research: sources/linux/drivers/parisc/gsc.h

## Purpose
`gsc.h` declares the shared register offsets, data structures, and helper APIs used by PA-RISC GSC-style ASIC drivers. It is the local contract between the common GSC interrupt code and chip-specific drivers such as LASI.

## Important APIs/Data Structures
- `OFFSET_IRR`, `OFFSET_IMR`, `OFFSET_IPR`, `OFFSET_ICR`, and `OFFSET_IAR` define common interrupt register offsets.
- `GSC_EIM_WIDTH` defines the transaction interrupt width for PA I/O architected devices.
- `struct gsc_irq` stores transaction address, transaction data, and Linux IRQ number.
- `struct gsc_asic` stores the parent parisc device, HPA, name/version/type, transaction IRQ state, and 32 local-to-global IRQ entries.
- Function prototypes expose allocation, claiming, assignment, fixup, setup, and demux helpers.

## Control Flow
There is no executable control flow in this header. Consumers allocate and initialize a `struct gsc_asic`, call the functions declared here, and use the defined offsets to program interrupt registers.

## Dependencies
The header depends on Linux interrupt types plus PA-RISC hardware and parisc-device definitions. It is private to `drivers/parisc` rather than a public architecture header.

## Integration Points
`gsc.c` implements all declared helpers. `lasi.c` consumes the structure, offsets, and helper prototypes. Other GSC-derived drivers can share the same interrupt model by including this header.

## Risks
The header has no include guard in the visible file body, so duplicate inclusion relies on current usage patterns. The fixed `global_irq[32]` size matches current ASIC interrupt register width; future ASICs with wider local interrupt fields would need a contract change.

## Test/Build Signals
The main signal is successful compilation of `gsc.c` and GSC consumers. Runtime validation is indirect through correct child IRQ assignment and interrupt delivery by drivers using `struct gsc_asic`.
