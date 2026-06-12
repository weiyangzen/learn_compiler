# Research: sources/linux/drivers/net/wireless/broadcom/b43/tables_phy_ht.c

## Purpose

`tables_phy_ht.c` contains the HT-PHY table payloads and table access routines for Broadcom b43 HT PHY hardware. It uploads the static HT lookup tables used during PHY initialization and provides common helpers for individual, variadic, and bulk table transactions.

## Important APIs/Data Structures

- Static arrays `b43_httab_0x12`, `b43_httab_0x27`, `b43_httab_0x26`, `b43_httab_0x25`, `b43_httab_0x2f`, per-core `0x1a`/`0x1b`/`0x1c` tables, and several `0x1f` through `0x24` arrays hold HT-PHY table payloads.
- `const u32 b43_httab_0x1a_0xc0_late[]` is externally declared by the header and guarded by `B43_HTTAB_1A_C0_LATE_SIZE`.
- Public accessors are `b43_httab_read`, `b43_httab_read_bulk`, `b43_httab_write`, `b43_httab_write_few`, and `b43_httab_write_bulk`.
- `b43_phy_ht_tables_init` is the public initializer that uploads the HT static table set.
- `httab_upload` is a local macro that couples `ARRAY_SIZE(data)` with `b43_httab_write_bulk`.

## Control Flow

The single-value and bulk read paths decode the high-nibble access type from the encoded offset, strip it to get the table address, write `B43_PHY_HT_TABLE_ADDR`, and then read low and optionally high data registers. The write path mirrors this sequence and warns when values exceed the selected 8- or 16-bit width. The variadic `b43_httab_write_few` path writes a small caller-supplied sequence after setting the table address once.

`b43_phy_ht_tables_init` first performs a compile-time size assertion for the late core-0 table. It then uploads each static table in a fixed order using width-specific `B43_HTTAB16` or `B43_HTTAB32` encodings. There is no revision branching in this file; all conditional selection is expected to happen at higher-level HT PHY initialization code.

## Dependencies

- Includes `b43.h`, `tables_phy_ht.h`, `phy_common.h`, and `phy_ht.h`.
- Uses PHY register helpers `b43_phy_read` and `b43_phy_write`.
- Uses HT-specific register constants `B43_PHY_HT_TABLE_ADDR`, `B43_PHY_HT_TABLE_DATALO`, and `B43_PHY_HT_TABLE_DATAHI`.
- Uses common kernel/b43 macros such as `ARRAY_SIZE`, `BUILD_BUG_ON`, and `B43_WARN_ON`.
- `b43_httab_write_few` depends on C varargs handling.

## Integration Points

This file implements the API declared in `tables_phy_ht.h`. HT PHY setup code calls `b43_phy_ht_tables_init` to seed hardware tables and can call the read/write helpers to inspect or patch table entries during calibration or later PHY programming. The exported late table array allows other HT PHY code to upload or reuse that payload separately from the standard init sequence.

## Risks

- Encoded offset width and payload element type must match; for example, passing a `u32` array to a `B43_HTTAB16` upload would corrupt element interpretation.
- `b43_httab_write_few` reads each vararg as `int`; callers must pass values compatible with default argument promotions and the requested width.
- Bulk helpers cast byte pointers to `u16 *` and `u32 *`, so they assume suitably aligned source/destination buffers on architectures used by this kernel code.
- The initializer has minimal compile-time size checking compared with the number of static payload arrays.

## Test/Build Signals

- Build validation checks that all register constants and helper prototypes resolve and that `b43_httab_0x1a_0xc0_late` has the expected size.
- Runtime warnings fire for invalid encoded access types and out-of-range 8-/16-bit writes.
- Hardware validation requires HT-PHY initialization on supported devices, because success depends on register-side table auto-increment and exact numeric table contents.
