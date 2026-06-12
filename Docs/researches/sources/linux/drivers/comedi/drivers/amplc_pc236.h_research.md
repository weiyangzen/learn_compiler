# Research: sources/linux/drivers/comedi/drivers/amplc_pc236.h

## Purpose
- Declares the shared interface between the PC236 ISA front-end, PCI-family front-ends, and the PC236 common helper.
- Encodes the small amount of board-specific callback behavior needed for interrupt enable/check handling.
- Defines the per-device private state shared across PC236-family drivers.

## Important APIs and Data Structures
- `struct pc236_board`: board name plus two optional callback hooks, one to update interrupt state and one to check/clear an interrupt source.
- `struct pc236_private`: stores a PLX local-config base for PCI variants and the `enable_irq` software latch.
- `amplc_pc236_common_attach()`: exported helper that builds the actual Comedi subdevices and optional IRQ path.

## Control Flow
- This header does not run code itself.
- Front-end drivers allocate `struct pc236_private`, provide a `struct pc236_board`, and call the common attach helper.
- The common helper consults the callback hooks when interrupt-enabled PC236-family variants need board-specific handling.

## Dependencies
- Depends only on basic kernel types and a forward declaration of `struct comedi_device`.
- Is consumed by `amplc_pc236.c` and `amplc_pc236_common.c` in this subset.

## Integration Points
- The callback hooks make the same common helper usable for both simple ISA boards and PCI variants that need PLX-backed interrupt acknowledge logic.
- `lcr_iobase` is unused by the ISA front-end but reserved for PCI-family implementations.

## Risks
- The interface is intentionally minimal and relies on callbacks for variant-specific behavior, so misuse is easy if a new front-end forgets to wire them consistently.
- There is no validation layer enforcing whether callbacks are required for a given board type.
- As a header-only contract, errors surface only when consumers compile or run.

## Test/Build Signals
- Header-only: no standalone module or runtime path.
- Build validation is indirect through successful compilation of the shared helper and any front-end drivers.
- The include guard `AMPLC_PC236_H_INCLUDED` prevents multiple inclusion issues.
