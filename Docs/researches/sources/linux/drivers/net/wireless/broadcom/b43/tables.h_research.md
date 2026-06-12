# Research: sources/linux/drivers/net/wireless/broadcom/b43/tables.h

## Purpose
`tables.h` exposes fixed-size PHY calibration and lookup table arrays used by b43 table-loading code. It is the public declaration layer for the data stored in `tables.c`.

## Important APIs/Data Structures
- Size macros include `B43_TAB_ROTOR_SIZE`, `B43_TAB_RETARD_SIZE`, `B43_TAB_FINEFREQA_SIZE`, `B43_TAB_FINEFREQG_SIZE`, `B43_TAB_NOISEA2_SIZE`, `B43_TAB_NOISEA3_SIZE`, `B43_TAB_NOISEG1_SIZE`, `B43_TAB_NOISEG2_SIZE`, `B43_TAB_NOISESCALE_SIZE`, `B43_TAB_SIGMASQR_SIZE`, `B43_TAB_RSSIAGC1_SIZE`, and `B43_TAB_RSSIAGC2_SIZE`.
- Extern arrays expose rotor, retard, fine frequency, noise, noise-scale, sigma-square, and RSSI AGC data.
- Element widths distinguish 32-bit rotor/retard tables from 16-bit calibration tables.

## Control Flow
This header has no executable logic. Consumers use the size macros to bound loops over the extern arrays, while `tables.c` validates that the actual array lengths match the declared constants.

## Dependencies
- Depends on kernel integer typedefs being visible to includers for `u16` and `u32`; this header itself does not include `<linux/types.h>`.
- Implemented by `tables.c`.

## Integration Points
- PHY initialization and calibration code includes this header to access shared static lookup tables.
- `tables.c` includes the header to keep definitions and declarations aligned.
- The declared data supports G/OFDM table programming and related PHY calculations.

## Risks
- Because the header omits an explicit type include, includers must already have `u16`/`u32` available.
- Size macros must stay synchronized with actual arrays or consumers can overrun/underrun table data. `tables.c` has compile-time checks for this.
- The header exposes raw arrays without semantic wrappers, so callers need to know which table applies to which PHY path.

## Test/Build Signals
- Header guard `B43_TABLES_H_` prevents duplicate declarations.
- Building `tables.c` validates size macros against real arrays.
- Runtime validation is indirect through successful PHY initialization, calibration, and table programming.
