# Research: sources/linux/drivers/net/dsa/mv88e6xxx/tcam.h

## Purpose

This header defines TCAM match layout sizes, destination port vector action modes, match-setting helpers, entry management prototypes, and exported TCAM operation tables.

## Important APIs and Data Structures

- `PAGE0_MATCH_SIZE`, `PAGE1_MATCH_SIZE`, and `TCAM_MATCH_SIZE` assumptions define how frame bytes are split across TCAM pages.
- `DPV_MODE_NOP`, `DPV_MODE_AND`, `DPV_MODE_OR`, and `DPV_MODE_REPLACE` encode destination port vector action semantics.
- `mv88e6xxx_tcam_match_set()` copies typed data and masks into a `struct mv88e6xxx_tcam_key` at a compile-time-checked offset.
- `mv88e6xxx_tcam_entry_add()`, `mv88e6xxx_tcam_entry_del()`, and `mv88e6xxx_tcam_entry_find()` are the public table-management APIs.

## Control Flow

The macro `mv88e6xxx_tcam_match_set()` expands to a compile-time bounds check and a call to `__mv88e6xxx_tcam_match_set()`, which copies data and mask bytes into the key arrays. The header otherwise has no runtime flow.

## Dependencies

The header relies on `struct mv88e6xxx_chip`, `struct mv88e6xxx_tcam_entry`, `struct mv88e6xxx_tcam_key`, `struct mv88e6xxx_tcam_ops`, `BUILD_BUG_ON()`, and `memcpy()` from the wider mv88e6xxx and kernel include context.

## Integration Points

`tcflower.c` uses the match-setting macro to translate flow dissector fields into TCAM key bytes. `tcam.c` implements the declared APIs and exported ops.

## Risks

The macro uses `sizeof(data)`, so callers must pass scalar or fixed objects whose size matches the intended hardware field. Offset mistakes can produce incorrect packet matches. If `TCAM_MATCH_SIZE` changes in the owning structures, page constants must remain consistent.

## Test and Build Signals

Compile-time bounds checking catches oversized constant-offset writes. Runtime validation is tied to tc flower offload tests that match EtherType, IP protocol, and IPv4 addresses.
