# Research: sources/linux/drivers/net/wireless/broadcom/b43/tables_lpphy.h

## Purpose

This header is the public interface for Broadcom b43 LP-PHY table access and initialization. It defines the encoded LP table offset format, names the TX power table locations for old and newer LP-PHY revisions, exposes single and bulk table read/write helpers, declares radio init-table upload routines, and publishes TX gain-table initialization APIs.

The header intentionally hides the large table payloads in `tables_lpphy.c` while giving other b43 LP-PHY code a compact way to address hardware tables by width, table number, and offset.

## Important APIs/Data Structures

`B43_LPTAB_TYPEMASK` reserves the high nibble of a 32-bit offset for an access-width tag. `B43_LPTAB_8BIT`, `B43_LPTAB_16BIT`, and `B43_LPTAB_32BIT` are the width tags consumed by the C implementation.

`B43_LPTAB8(table, offset)`, `B43_LPTAB16(table, offset)`, and `B43_LPTAB32(table, offset)` encode a hardware table selector as `table << 10`, combine it with an entry offset, and add the width tag. Callers pass the resulting value to the LP table access helpers.

`B43_LPTAB_TXPWR_R2PLUS` and `B43_LPTAB_TXPWR_R0_1` name the TX power lookup table base offsets for PHY revisions `>= 2` and `< 2`. The newer table is 32-bit table `0x07`; the older table is 32-bit table `0xA0`.

`b43_lptab_read()` and `b43_lptab_write()` provide single-entry access. `b43_lptab_read_bulk()` and `b43_lptab_write_bulk()` provide sequential table access and explicitly use typed host-endian arrays rather than raw byte arrays.

`struct lpphy_tx_gain_table_entry` is a five-byte logical TX gain row with `gm`, `pga`, `pad`, `dac`, and `bb_mult` fields. It is the data contract for `lpphy_write_gain_table()` and `lpphy_write_gain_table_bulk()`.

`b2062_upload_init_table()`, `b2063_upload_init_table()`, `lpphy_rev0_1_table_init()`, `lpphy_rev2plus_table_init()`, and `lpphy_init_tx_gain_table()` expose the main radio/table initialization phases.

## Control Flow

The header has no executable control flow, but it defines the calling model used by the implementation. Callers create encoded offsets with the `B43_LPTAB*()` macros, then pass those offsets to single or bulk read/write functions. The implementation decodes the width tag and strips it before touching hardware registers.

Initialization control flow is split by hardware generation. Radio-specific callers choose `b2062_upload_init_table()` or `b2063_upload_init_table()`. PHY table callers choose `lpphy_rev0_1_table_init()` for revisions 0 and 1 or `lpphy_rev2plus_table_init()` for revision 2 and newer. `lpphy_init_tx_gain_table()` is a higher-level TX gain initializer that chooses the concrete gain table from revision, board flags, and band state.

## Dependencies

This header depends on b43 and kernel type declarations being visible to users: `struct b43_wldev`, `u32`, and `u8` are referenced but not defined here. In normal use, this is satisfied by including it from b43 driver sources that already include the central driver headers.

The width-encoding macros are coupled to `tables_lpphy.c`, which masks with `B43_LPTAB_TYPEMASK` and switches on the three width constants. They are also coupled to LP-PHY hardware table addressing because the table number is shifted by 10 before being combined with the element offset.

The initialization prototypes depend on radio register definitions, PHY register definitions, SPROM board flags, and band state indirectly through their implementation.

## Integration Points

Other LP-PHY source files should include this header when they need to read or write LP tables without duplicating table-address encoding. The macros provide a stable interface for callers to identify access width and table number while keeping the hardware register sequence centralized in `tables_lpphy.c`.

The radio upload prototypes are integration points for radio initialization code that already knows whether a device uses a 2062 or 2063 radio. The revision-specific table initialization prototypes are integration points for PHY bring-up paths after the LP-PHY revision is known.

The TX gain entry struct allows code outside `tables_lpphy.c` to construct or patch individual logical gain rows while leaving revision-specific packing to the implementation.

## Risks

The encoded offset format has no type safety. Passing a raw hardware address without a `B43_LPTAB_*BIT` tag, or using the wrong width tag for a table, reaches the default warning path or programs values through the wrong access width.

`B43_LPTAB8/16/32` do not mask `table` or `offset` before combining them. Overlarge arguments can overlap the width tag or exceed the implementation's `0xFFFF` post-mask address expectation.

The bulk access comment is important: callers must pass arrays of the element type implied by the width tag. Treating the data pointer as a byte buffer can produce endian or alignment bugs.

`struct lpphy_tx_gain_table_entry` uses compact `u8` fields. The implementation shifts these values into packed hardware words, so out-of-range logical values cannot be represented and semantic validation must happen before or during table construction.

## Test/Build Signals

Compile signals include successful inclusion from LP-PHY b43 sources, no missing `struct b43_wldev` or integer type definitions, and matching prototypes with the definitions in `tables_lpphy.c`.

Behavioral signals are indirect: callers using these declarations should initialize LP-PHY devices without hitting `B43_WARN_ON` paths in the implementation, and table read/write users should observe correct values for 8-bit, 16-bit, and 32-bit accesses on supported hardware.
