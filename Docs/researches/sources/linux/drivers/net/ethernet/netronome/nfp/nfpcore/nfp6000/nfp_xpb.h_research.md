# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000/nfp_xpb.h

## Purpose
Defines NFP6000 XPB address construction and decoding macros for island and device addressing.

## Important APIs/Data Structures
- `NFP_XPB_OVERLAY(island)` encodes a six-bit island number into the XPB overlay address bits.
- `NFP_XPB_ISLAND(island)` builds the base XPB island address.
- `NFP_XPB_ISLAND_of(offset)` extracts the encoded island from an XPB offset.
- `NFP_XPB_DEVICE(island, slave, device)` builds an XPB device address from island, slave, and device IDs.

## Control Flow
This header contains only macro arithmetic. The macros mask island, slave, and device fields into the positions expected by NFP6000 XPB addressing.

## Dependencies
No direct include dependencies beyond the includer providing integer context.

## Integration Points
NFP core and debug dump code use XPB addresses for low-level register access, especially where firmware dump specs request XPB CSR ranges.

## Risks
These are hardware address encodings; changing masks or shifts breaks XPB register access. The island extraction macro assumes offsets use the same overlay format created by `NFP_XPB_OVERLAY()`.

## Test/Build Signals
Build signals are macro-only. Runtime signals include successful XPB CSR reads and correct island/device targeting in debug dumps or low-level diagnostic paths.
