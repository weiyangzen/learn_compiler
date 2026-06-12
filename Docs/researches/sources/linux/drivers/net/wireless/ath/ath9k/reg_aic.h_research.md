# Research: sources/linux/drivers/net/wireless/ath/ath9k/reg_aic.h

## Purpose
`reg_aic.h` defines ath9k register offsets and bitfields for AIC, the adaptive interference cancellation hardware used with Bluetooth coexistence. It maps AIC control, status, and SRAM access registers for two PHY chains/banks.

## Important APIs/Data Structures
- The file exposes only preprocessor constants.
- `AR_PHY_AIC_CTRL_*_B0` and `AR_PHY_AIC_CTRL_*_B1` identify AIC control registers for bank 0 and bank 1.
- `AR_PHY_AIC_STAT_*_B0` and `AR_PHY_AIC_STAT_*_B1` identify status registers used to observe calibration and monitor state.
- `AR_PHY_AIC_SRAM_ADDR_*` and `AR_PHY_AIC_SRAM_DATA_*` define the address/data path for AIC SRAM entries.
- Field masks such as `AR_PHY_AIC_ENABLE`, `AR_PHY_AIC_CAL_ENABLE`, `AR_PHY_AIC_MON_ENABLE`, `AR_PHY_AIC_CAL_DONE`, `AR_PHY_AIC_MON_DONE`, and `AR_PHY_AIC_SRAM_VALID` are the main enable/status interface.
- Tuning fields cover WLAN frequency, Bluetooth TX power thresholds, RSSI bounds, calibration settling, hop counts, attenuation estimates, and SRAM attenuation/sign fields.

## Control Flow
There is no executable flow. AIC flow is represented by hardware state bits: software enables AIC or calibration, observes active/done/error status, and reads or writes SRAM fields through the defined address/data registers.

## Dependencies
- Address expressions depend on base macros such as `AR_SM_BASE`, `AR_SM1_BASE`, and `AR_AGC_BASE`, which are defined in ath9k PHY register headers.
- Consumers depend on standard ath9k register access macros to apply the masks and shifts.

## Integration Points
- AIC implementation code can use this header to configure calibration, monitor interference, and populate AIC SRAM for both RF chains.
- The `AR_PHY_BT_COEX_4` and `AR_PHY_BT_COEX_5` offsets link AIC behavior to Bluetooth coexistence PHY controls.
- MCI/BT coexistence code can use AIC status and control fields to coordinate WLAN behavior around Bluetooth activity.

## Risks
- These bitfields are calibration-sensitive; wrong shifts or thresholds can degrade receive performance or Bluetooth coexistence instead of failing at build time.
- Bank-specific offsets must be used with the correct RF chain. Applying bank 0 values to bank 1, or vice versa, can leave one chain uncalibrated.
- SRAM field layout is dense, so malformed masks can corrupt adjacent attenuation or sign fields.

## Test/Build Signals
- Build coverage should include ath9k AIC and Bluetooth coexistence code that includes this header.
- Runtime signals include successful AIC calibration completion, stable monitor status, and absence of coexistence regressions on hardware that supports AIC.
- Useful hardware checks include comparing calibration done/error bits and verifying expected SRAM valid entries after AIC setup.
