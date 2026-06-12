# Research: sources/linux/drivers/net/wireless/broadcom/b43/tables_nphy.h

## Purpose

`tables_nphy.h` is the public N-PHY table contract for the b43 driver. It defines N-PHY table offset encodings, table size constants, calibration data structures, external table declarations, and helper prototypes implemented by `tables_nphy.c`.

## Important APIs/Data Structures

- `struct b43_phy_n_sfo_cfg` stores six bandwidth-related SFO PHY register/table values.
- `struct nphy_txiqcal_ladder` models a TX IQ calibration ladder entry with percentage and envelope gain fields.
- RF control override descriptors are split by hardware generation: `nphy_rf_control_override_rev2`, `nphy_rf_control_override_rev3`, and `nphy_rf_control_override_rev7`.
- `struct nphy_gain_ctl_workaround_entry` groups gain tables, initialization gains, clipping thresholds, CRS minima, and clip values used by gain-control workarounds.
- Offset encoding macros `B43_NTAB8`, `B43_NTAB16`, and `B43_NTAB32` pack table number, table offset, and access width into one `u32`.
- Named table macros such as `B43_NTAB_FRAMESTRUCT`, `B43_NTAB_C0_GAINCTL`, and `_R3`/`_R7` variants identify table locations across N-PHY revisions.
- Public functions expose read/write, bulk read/write, table initialization, gain table selection, RF power offset selection, gain workaround selection, and rev7 RF override lookup.

## Control Flow

The header itself contains no executable control flow, but it shapes the flow used by N-PHY implementation code. Callers construct encoded offsets with the macros, pass them to the accessors, and the implementation decodes the type mask to choose 8-, 16-, or 32-bit PHY table transactions. Initialization and calibration code use the size macros and extern arrays to select payloads that match the target revision.

## Dependencies

- Includes `<linux/types.h>` for fixed-width integer types.
- Forward-declares `struct b43_wldev` so helper prototypes can avoid pulling in the full device definition.
- The function signatures depend on kernel-style integer types, `bool`, and b43 driver data types defined in included or prior headers at the include site.
- The macros depend on the N-PHY hardware table addressing convention where table ids are shifted by 10 and width tags occupy the high nibble.

## Integration Points

This header is included by `tables_nphy.c` and by other N-PHY source files that need to access N-PHY tables or calibration constants. It is the ABI boundary for N-PHY table initialization and calibration helpers within the b43 module, especially for code that loads TX gain tables, performs IQ/LO calibration, or applies RF control overrides.

## Risks

- The encoded offset macros assume table ids and offsets fit into the lower address field; callers can create invalid offsets if they bypass named macros.
- Size constants must stay synchronized with static arrays in `tables_nphy.c`; only the arrays checked by `assert_ntab_array_sizes` receive compile-time coverage.
- Several extern arrays have implicit sizes, so misuse can rely on separate size constants or call-site knowledge.
- The mutable workaround entry pointer returned by `b43_nphy_get_gain_ctl_workaround_ent` exposes internal static state to callers.

## Test/Build Signals

- Build failures surface if prototypes no longer match definitions in `tables_nphy.c` or if required types are unavailable at include sites.
- Compile-time array size checks in `tables_nphy.c` are the main guard for many table size macros defined here.
- Functional confidence depends on b43 N-PHY initialization and calibration paths compiling and running on supported PHY/radio combinations.
