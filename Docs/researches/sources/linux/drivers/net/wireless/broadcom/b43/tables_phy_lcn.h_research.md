# Research: sources/linux/drivers/net/wireless/broadcom/b43/tables_phy_lcn.h

## Purpose

`tables_phy_lcn.h` defines the internal b43 interface for LCN-PHY hardware tables. It encodes table address widths, declares the LCN table access helpers, exposes the TX gain table size, and declares the LCN table initializer.

## Important APIs/Data Structures

- `B43_LCNTAB_TYPEMASK`, `B43_LCNTAB_8BIT`, `B43_LCNTAB_16BIT`, and `B43_LCNTAB_32BIT` define the encoded type field used by the implementation.
- `B43_LCNTAB8`, `B43_LCNTAB16`, and `B43_LCNTAB32` pack table id, offset, and width into a single `u32`.
- `B43_LCNTAB_TX_GAIN_SIZE` fixes the LCN TX gain table length at 128 entries.
- Public prototypes include single and bulk table reads/writes plus `b43_phy_lcn_tables_init`.

## Control Flow

The header has no executable flow. It determines how callers form offsets and how much data the C implementation will read or write for each table operation. The initializer declaration is the entry point from LCN PHY setup into static table upload, TX gain programming, RF power handling, and PAPD compensation cleanup.

## Dependencies

- Relies on include-site availability of `u32`, `size_t`/integer types where needed, and `struct b43_wldev`.
- The macros assume the LCN-PHY table address format uses table id shifted by 10 with the width tag in the high nibble.
- Implemented by `tables_phy_lcn.c` and used by LCN PHY code in the b43 driver.

## Integration Points

LCN PHY code includes this header to initialize LCN tables or perform table reads/writes without duplicating the low-level address/data register protocol. The TX gain size macro is shared with the implementation loop that loads 128 gain entries into hardware table 7.

## Risks

- The header does not include `<linux/types.h>` or forward-declare `struct b43_wldev`; include order must provide those declarations.
- Width macro misuse can make callers and hardware disagree on element size.
- `B43_LCNTAB_TX_GAIN_SIZE` must remain synchronized with any TX gain arrays used by `tables_phy_lcn.c`.

## Test/Build Signals

- Compile failures catch missing types and prototype/definition mismatches.
- Runtime warning coverage is in the C file for invalid type encodings and oversized values.
- Device validation should confirm that callers use matching width macros for 8-, 16-, and 32-bit LCN table entries.
