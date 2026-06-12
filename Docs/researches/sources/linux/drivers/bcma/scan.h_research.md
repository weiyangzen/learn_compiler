# Research: sources/linux/drivers/bcma/scan.h

## Purpose
This header defines the constants used by `scan.c` to parse BCMA enumeration ROM entries. It is a compact contract for decoding component-info words, address descriptors, tag types, and base addresses used during bus discovery.

## Important APIs/Data Structures
- `BCMA_ADDR_BASE` and `BCMA_WRAP_BASE`: default base addresses used during scanning and wrapper calculations.
- EROM tag bits such as `SCAN_ER_VALID`, `SCAN_ER_TAG`, `SCAN_ER_TAG_CI`, `SCAN_ER_TAG_MP`, `SCAN_ER_TAG_ADDR`, `SCAN_ER_TAG_END`.
- Component-info masks/shifts: `SCAN_CIA_*` and `SCAN_CIB_*`.
- Address-descriptor fields: `SCAN_ADDR_AG32`, `SCAN_ADDR_SZ`, `SCAN_ADDR_TYPE_*`, `SCAN_ADDR_PORT`, `SCAN_ADDR_ADDR`.
- Size-descriptor fields: `SCAN_SIZE_SZ_ALIGN`, `SCAN_SIZE_SZ`, `SCAN_SIZE_SG32`.

## Control Flow
- This file has no executable logic; its control-flow role is indirect.
- `scan.c` uses these macros to decide whether an EROM entry is valid, whether it describes a component, master port, bridge, slave wrapper, or master wrapper, and how to extract addresses and metadata from the packed words.

## Dependencies
- None beyond standard preprocessing; it is consumed by BCMA scanning code.

## Integration Points
- Included directly by `scan.c` and `host_soc.c`.
- It forms the low-level decoding contract that all BCMA bus scanning relies on.

## Risks
- The macros encode hardware bit layouts; if future BCMA generations alter descriptor layout, the parser in `scan.c` would silently misdecode data unless this header is updated in lockstep.
- `SCAN_ER_TAGX` intentionally ignores one bit for address-tag checks; that nuance is easy to misuse outside the current parser.

## Test/Build Signals
- Build signal is simple inclusion/compilation by `scan.c`.
- Runtime validation happens indirectly when `bcma_bus_scan()` discovers the right core inventory and address windows.
