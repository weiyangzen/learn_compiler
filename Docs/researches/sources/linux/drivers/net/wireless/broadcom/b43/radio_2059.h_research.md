# Research: sources/linux/drivers/net/wireless/broadcom/b43/radio_2059.h

## Purpose
`radio_2059.h` declares the Broadcom 2059 radio register constants and channel-entry structure used by HT-PHY radio setup. It exposes the small public API for uploading init tables and resolving channel data.

## Important APIs/Data Structures
- Core selectors `R2059_C1`, `R2059_C2`, `R2059_C3`, and `R2059_ALL` identify individual or all radio cores.
- Register macros such as `R2059_RCAL_CONFIG`, `R2059_RFPLL_MASTER`, `R2059_RCCAL_*`, and `R2059_RCAL_STATUS` name calibration, RFPLL, crystal, and RCCAL registers.
- `struct b43_phy_ht_channeltab_e_radio2059` stores a frequency, 2059 radio synthesizer/RXTX values, and nested `struct b43_phy_ht_channeltab_e_phy` bandwidth settings.
- Public APIs are `r2059_upload_inittabs()` and `b43_phy_ht_get_channeltab_e_r2059()`.

## Control Flow
There is no executable logic in this header. It defines the data shape used when implementation code selects channel entries by frequency, then applies the named radio fields and nested PHY bandwidth fields during HT-PHY channel changes.

## Dependencies
- Includes `<linux/types.h>` for kernel integer types.
- Includes `phy_ht.h` for `struct b43_phy_ht_channeltab_e_phy`.
- Declarations refer to `struct b43_wldev`, supplied by b43 core headers in consuming files.

## Integration Points
- `radio_2059.c` owns the static tables and implements the declared functions.
- HT-PHY setup code uses the returned channel-entry pointer to program 2059 radio and PHY state.
- Register selectors are used with b43 radio access helpers to address per-core or all-core registers.

## Risks
- `R2059_ALL` is a bank selector, not a raw register offset; incorrect composition with register constants can address the wrong hardware region.
- The channel-entry structure contains many adjacent `u8` hardware values. Initializer order must match the struct exactly.
- The header exposes only lookup by frequency; callers need separate handling for `NULL` when a channel is absent.

## Test/Build Signals
- Header guard `B43_RADIO_2059_H_` prevents duplicate definitions.
- Building `radio_2059.c` validates the field names and type dependencies.
- Hardware validation is needed for calibration and channel-tuning correctness.
