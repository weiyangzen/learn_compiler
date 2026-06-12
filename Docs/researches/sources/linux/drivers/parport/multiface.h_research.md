# Research: sources/linux/drivers/parport/multiface.h

## Purpose

This header defines common Multiface board register offsets used by Amiga expansion-card drivers. In this work item it is consumed by `parport_mfc3.c` to locate the MC6821 PIA block on a Multiface III card.

## Important APIs/Data Structures

- Include guard `_MULTIFACE_H_` protects the header.
- `PIA_REG_PADWIDTH` defines the PIA register padding width.
- `DUARTBASE`, `PITBASE`, `ROMBASE`, and `PIABASE` define offsets from the board base address for board subcomponents.

## Control Flow

- There is no runtime control flow in this header.
- Consumers include it and add the offsets to bus resource bases during hardware probing.

## Dependencies

- No external headers are included.
- Assumes the consuming driver understands the Multiface memory map and performs any bus-address translation.

## Integration Points

- `parport_mfc3.c` uses `PIABASE` with a Zorro device resource start address to find the PIA backing the parallel port.
- The definitions are broad enough for SerialMaster and Multiface Card II/III code, though only the MFC3 parport path is in this subset.

## Risks

- The constants are raw offsets with no type safety or bounds checking.
- Incorrect board identification or resource base handling in a consumer would map these offsets to the wrong hardware registers.
- `PIA_REG_PADWIDTH` is defined here but not used in the listed MFC3 source.

## Test/Build Signals

- Build signal: including this header should provide `PIABASE` for MFC3 probe code.
- Runtime signal: successful MFC3 probing depends on `z->resource.start + PIABASE` pointing to a valid `struct pia`.
