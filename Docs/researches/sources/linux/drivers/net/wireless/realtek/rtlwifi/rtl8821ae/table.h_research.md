# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/table.h

## Purpose
`table.h` declares the RTL8821AE/RTL8812AE static configuration tables exported by `table.c`. It is the compile-time contract for PHY, RF, MAC, AGC, power-group, and transmit-power-limit data consumers.

## Important APIs/data structures
- Declared `u32` arrays and length variables for:
  - PHY register tables.
  - PHY power-group tables.
  - RF radio path A/B tables.
  - MAC register tables.
  - AGC tables.
- Declared `const char *` arrays and lengths for:
  - `RTL8812AE_TXPWR_LMT`
  - `RTL8821AE_TXPWR_LMT`

## Control flow
- This header has no executable flow. It provides extern declarations guarded by `__RTL8821AE_TABLE__H_`.

## Dependencies
- Includes `<linux/types.h>` for `u32`.
- Depends on `table.c` to define every extern symbol.

## Integration points
- Included by chip initialization paths that load Realtek hardware tables.
- Included by `sw.c` and other RTL8821AE source files that need table symbol visibility.
- Bridges chip-specific table definitions to shared PHY/RF configuration parsers.

## Risks
- Missing, renamed, or type-changed externs will break compilation or link.
- Length variables are declared as writable `u32`, mirroring `table.c`; code should treat them as read-only.
- Power-limit arrays are arrays of string pointers, so consumers must not attempt to modify pointed-to literals.

## Test/build signals
- Successful compile/link of the RTL8821AE module confirms declarations match `table.c`.
- Any unresolved `RTL8821AE_*` or `RTL8812AE_*` symbol indicates table contract drift.
- Runtime table loading for both supported hardware types indirectly validates that all expected arrays and lengths are reachable.
