# Research: sources/linux/drivers/net/wireless/broadcom/b43/tables.c

## Purpose
`tables.c` stores legacy b43 PHY lookup/calibration tables and provides helper functions for reading and writing OFDM and G-PHY hardware tables. It is both a static data source and a small register-access abstraction.

## Important APIs/Data Structures
- Static exported constant arrays include `b43_tab_rotor`, `b43_tab_retard`, `b43_tab_finefreqa`, `b43_tab_finefreqg`, noise tables, noise-scale tables, sigma-square tables, and RSSI AGC tables.
- `assert_sizes()` uses `BUILD_BUG_ON()` to check that header-declared table sizes match the actual arrays.
- OFDM helpers: `b43_ofdmtab_read16()`, `b43_ofdmtab_write16()`, `b43_ofdmtab_read32()`, and `b43_ofdmtab_write32()`.
- G-table helpers: `b43_gtab_read()` and `b43_gtab_write()`.
- `struct b43_phy_g` cached fields `ofdmtab_addr_direction` and `ofdmtab_addr` are used to avoid unnecessary table-control writes.

## Control Flow
The OFDM helpers compute `addr = table + offset`. If the cached direction does not match the operation or the requested address is not the implicit next address, they write `B43_PHY_OTABLECTL`. They update the cached address and then read or write `B43_PHY_OTABLEI` and, for 32-bit values, `B43_PHY_OTABLEQ`.

The G-table helpers are simpler: they always write `B43_PHY_GTABCTL` with `table + offset`, then access `B43_PHY_GTABDATA`.

The static calibration arrays are not traversed in this file; other PHY code consumes them by symbol.

## Dependencies
- Includes `b43.h` for `struct b43_wldev`, PHY read/write helpers, `ARRAY_SIZE`, and `BUILD_BUG_ON`.
- Includes `tables.h` for table-size constants and extern declarations.
- Includes `phy_g.h` for `struct b43_phy_g` and OFDM table direction constants.

## Integration Points
- G/OFDM PHY setup code consumes the constant arrays as firmware-like calibration data.
- PHY table accessors are used by code that must program or inspect hardware lookup tables through b43 PHY registers.
- `tables.h` exposes the static arrays to other source files, while function prototypes appear to be available through broader b43 headers.

## Risks
- The `assert_sizes()` call is unreachable after a `return` in `b43_ofdmtab_read16()`, but it still type-checks and may have been intended as a compile-time assertion anchor.
- Cached OFDM table address/direction state must remain coherent with all hardware table accesses; any direct writes elsewhere can invalidate the optimization.
- Endianness/order of 32-bit OFDM table access is explicit: high half comes from or goes to `OTABLEQ`, low half to `OTABLEI`.
- The arrays are hard-coded calibration constants; accidental edits can degrade PHY behavior without compile errors.

## Test/Build Signals
- Compile-time `BUILD_BUG_ON()` expressions validate array sizes when the compiler parses `assert_sizes()`.
- Successful build validates exported array declarations against `tables.h`.
- Runtime signals include correct PHY calibration behavior and correct table reads/writes through hardware registers on supported G/OFDM devices.
