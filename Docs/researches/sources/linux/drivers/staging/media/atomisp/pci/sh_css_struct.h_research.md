# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_struct.h

## Purpose
This header defines the global `struct sh_css` state object for the AtomISP CSS subsystem.

## Important APIs/Data Structures
`struct sh_css` tracks active and all known pipes, allocation/free/flush callbacks, ISP2401 extended allocation callbacks, ISP2400 flags, continuous/raw/MIPI frame pools, metadata buffers, MIPI size tracking, SP binary address, page-table base, IRQ type, pipe counter, and hardware generation type. It defines `IPU_2400`, `IPU_2401`, `IS_2400()`, `IS_2401()`, and declares external `my_css`.

## Control Flow
The file does not execute code. It establishes the state that higher-level CSS initialization, stream management, and SP/ISP configuration code reads and mutates across the driver lifetime.

## Dependencies
It depends on type support, system-local address/ID definitions, CSS pipeline and pipe public types, frame types, queue definitions, and IRQ types.

## Integration Points
`my_css` is the shared state anchor for pipe lookup, hardware-generation checks, MIPI buffering, SP firmware address storage, and allocation callbacks across the AtomISP CSS code.

## Risks
This is global mutable subsystem state. Incorrect `type` selection changes hardware-specific branches. Pipe arrays depend on `IA_CSS_PIPELINE_NUM_MAX`, and comments note that pipe numbers are reused as SP thread IDs, making limit drift hazardous.

## Test and Build Signals
Build signals include all CSS modules agreeing on `struct sh_css`. Runtime signals include correct IPU2400/2401 branching, stable pipe registration, valid MIPI frame accounting, and no stale active-pipe references after teardown.
