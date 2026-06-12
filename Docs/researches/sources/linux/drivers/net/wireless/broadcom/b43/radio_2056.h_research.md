# Research: sources/linux/drivers/net/wireless/broadcom/b43/radio_2056.h

## Purpose
`radio_2056.h` is the public register-map and channel-table contract for Broadcom 2056 radio support in the b43 N-PHY path. It does not implement behavior itself; it gives other radio/PHY code stable symbolic names for 2056 synthesizer, TX, RX, all-TX, and all-RX register banks and declares the routines that upload initialization/channel state.

## Important APIs/Data Structures
- Register bank selectors: `B2056_SYN`, `B2056_TX0`, `B2056_TX1`, `B2056_RX0`, `B2056_RX1`, `B2056_ALLTX`, and `B2056_ALLRX` encode the high address bits used to target radio cores.
- Large `B2056_SYN_*`, `B2056_TX_*`, and `B2056_RX_*` macro families provide names for PLL, logen, gain, calibration, TSSI, LPF, RSSI, VGA, and spare radio registers.
- Power/select bit macros such as `B2056_LNA1_A_PU`, `B2056_MIXA_PU_I`, `B2056_TIA_PU`, `B2056_BB_LPF_PU`, `B2056_RSSI_*`, and `B2056_VCM_MASK` document small field values used by callers.
- `struct b43_nphy_channeltab_entry_rev3` describes one channel-switch entry: frequency, many 2056 radio register values for both cores, and N-PHY SFO PHY register settings through `struct b43_phy_n_sfo_cfg`.
- Declared APIs are `b2056_upload_inittabs()`, `b2056_upload_syn_pll_cp2()`, and `b43_nphy_get_chantabent_rev3()`.

## Control Flow
This header has no executable control flow. At build time it feeds symbolic constants and prototypes into implementation units. At runtime, implementation code is expected to select a channel entry by frequency, program synthesizer/TX/RX registers using the banked macros, optionally upload initial tables, and apply PLL CP2 values depending on band.

## Dependencies
- Includes `<linux/types.h>` for fixed-width integer and boolean-related kernel types used by the declarations.
- Includes `tables_nphy.h` for `struct b43_phy_n_sfo_cfg`.
- Forward API signatures depend on `struct b43_wldev`, supplied by b43 core headers in consuming files.

## Integration Points
- N-PHY channel switching integrates through `b43_nphy_get_chantabent_rev3()` and the channel entry structure.
- Radio initialization paths integrate through `b2056_upload_inittabs()` and `b2056_upload_syn_pll_cp2()`.
- Register macros are intended for low-level radio access helpers such as `b43_radio_write()` in implementation files.

## Risks
- The file is a dense hardware register contract; incorrect macro addresses or bit masks can silently misprogram RF hardware.
- Bank selectors use shifted high bits, so mixing raw offsets and banked addresses incorrectly can target the wrong core or all cores.
- The channel-entry structure is wide and positional. Table initializers must keep field order exactly aligned with the struct.
- No implementation is present here, so mismatches between declarations and implementation are only caught at compile/link time.

## Test/Build Signals
- Header guard `B43_RADIO_2056_H_` prevents duplicate definition.
- Successful kernel compilation validates macro syntax, type availability, and prototype consistency.
- Runtime confidence requires exercising N-PHY 2056 initialization and channel switching on matching hardware because the main correctness signal is hardware behavior.
