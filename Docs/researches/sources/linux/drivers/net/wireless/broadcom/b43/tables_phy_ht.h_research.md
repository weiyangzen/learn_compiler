# Research: sources/linux/drivers/net/wireless/broadcom/b43/tables_phy_ht.h

## Purpose

`tables_phy_ht.h` declares the b43 HT-PHY table interface. It provides width-tagged table offset macros, prototypes for HT table accessors, the HT table initializer, and an externally visible late-upload table.

## Important APIs/Data Structures

- `B43_HTTAB_TYPEMASK`, `B43_HTTAB_8BIT`, `B43_HTTAB_16BIT`, and `B43_HTTAB_32BIT` define the encoded access-width field.
- `B43_HTTAB8`, `B43_HTTAB16`, and `B43_HTTAB32` combine a table id, entry offset, and width tag into the `u32` offset consumed by the implementation.
- Accessor prototypes cover single reads/writes, bulk reads/writes, and `b43_httab_write_few` for short literal sequences.
- `b43_phy_ht_tables_init` exposes the static HT table upload operation.
- `B43_HTTAB_1A_C0_LATE_SIZE` and `b43_httab_0x1a_0xc0_late[]` let other HT code validate and use the late table payload.

## Control Flow

The header does not execute logic. Its macros determine how callers encode table transactions; `tables_phy_ht.c` later decodes the type mask and chooses the correct HT table data-register sequence. The initializer prototype marks the point where higher-level HT PHY code enters the table upload sequence.

## Dependencies

- Relies on the including translation unit to have `u32`, `size_t`, and `struct b43_wldev` visible.
- The offset macros encode the HT-PHY hardware addressing convention: table id shifted by 10, entry offset in the low bits, and width in the high nibble.
- The declarations are implemented by `tables_phy_ht.c` and are meant for use by the broader b43 HT PHY code.

## Integration Points

HT PHY setup code includes this header to call `b43_phy_ht_tables_init` and use table helpers without knowing the register-level address/data sequencing. Calibration code can use `b43_httab_read*` and `b43_httab_write*` for targeted table inspection or updates, while the late table declaration supports staged HT table programming.

## Risks

- The header has no include of `<linux/types.h>` or a forward declaration for `struct b43_wldev`; include order must provide those names.
- Wrong width macro selection changes how the implementation reads/writes the hardware data registers.
- The lone table size macro only covers `b43_httab_0x1a_0xc0_late`; other table arrays in the C file rely on local use and review rather than public size constants.

## Test/Build Signals

- Compile errors identify missing prerequisite type declarations or prototype/definition drift.
- The C implementation's `BUILD_BUG_ON` validates the externally declared late table size.
- Functional validation comes from successful HT-PHY initialization and absence of `B43_WARN_ON` warnings during table access.
