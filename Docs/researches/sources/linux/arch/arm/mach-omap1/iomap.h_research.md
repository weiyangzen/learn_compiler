# Research: sources/linux/arch/arm/mach-omap1/iomap.h

## Purpose
Defines the base physical address, span, and derived virtual base for the common OMAP1 I/O mapping window.

## Important APIs/Data Structures
- `OMAP1_IO_PHYS`
- `OMAP1_IO_SIZE`
- `OMAP1_IO_VIRT`

## Control Flow
- No runtime behavior; these constants parameterize the mapping built in `io.c`.

## Dependencies
- Depends on `OMAP1_IO_OFFSET` from `hardware.h`.
- Used by `io.c` and board files that extend the common mapping.

## Integration Points
- The values here are the foundation for `OMAP1_IO_ADDRESS(pa)` translation across the OMAP1 codebase.

## Risks
- Any error in these constants would corrupt virtually all direct peripheral register access.

## Test/Build Signals
- Build signal is successful inclusion where the mapping constants are needed.
- Runtime validation is indirect through functioning low-level register access after `omap1_map_io()`.
