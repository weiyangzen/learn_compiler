# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_hw.h

## Purpose
- This header is the original driver's core hardware register and descriptor contract.
- It defines ring manager registers, ENET block offsets, MAC/MDIO/stat/PCS register offsets, descriptor field positions, error codes, ring ownership helpers, raw descriptor layouts, and exported hardware APIs.

## Important APIs/Data Structures
- Inline helpers include `xgene_set_bits()`, `xgene_get_bits()`, descriptor empty marking/checking, ring owner/bufnum extraction, buffer-pool detection, free-pool selection, and slot-count calculation.
- Enums define resource manager IDs, ring configuration sizes, ring types, ring owners, ring buffer numbers, and Ethernet error codes.
- Prototypes include error parsing, MDIO/PHY lifecycle, ring manager initialization, MAC/stat indirect access, and extern ops tables for GMAC port/ring implementations.

## Control Flow
- The header itself is declarative, but it drives descriptor encoding/decoding in the datapath, ring setup in hardware modules, error parsing, and MDIO/MAC/stat access.
- Main and hardware files use the inline ring helpers to derive destination ring numbers, buffer-pool IDs, and descriptor slot counts.

## Dependencies
- Includes `xgene_enet_main.h`, creating a tight mutual private-header relationship through include guards and forward declarations.
- Requires Linux bit, endian, MMIO, DMA, and networking types from the broader include context.

## Integration Points
- Shared by main datapath, generic GMAC hardware, SGMAC, XGMAC, ring2, classifier, and ethtool modules.
- Exports `xgene_gmac_ops`, `xgene_gport_ops`, and `xgene_ring1_ops` consumed by main setup.

## Risks
- Hardware constants are extensive and low-level; small field mistakes can cause DMA corruption, wrong queue selection, or broken MAC/PHY programming.
- The listed file contains duplicate definitions such as `TR64_ADDR` and duplicate-looking private fields in related headers, so compile warnings and maintenance drift should be watched.
- The mutual include relationship with `xgene_enet_main.h` is fragile even with guards.

## Test/Build Signals
- Build signal is successful compilation of all original X-Gene objects against this shared register/descriptor map.
- Runtime signals include correct descriptor processing, ring manager setup, MAC/stat indirect access, and meaningful error parsing.
