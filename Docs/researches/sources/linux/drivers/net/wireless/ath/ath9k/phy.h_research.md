# Research: sources/linux/drivers/net/wireless/ath/ath9k/phy.h

## Purpose

`phy.h` is a compact PHY register and bitfield definition header. It defines channel selector formulas, PHY register base addressing, TX gain/control bit masks, CLC table fields, antenna swap/reduce constants, chip ID register, spur frequency fields, PLL registers, and antenna-diversity LNA configuration enum values.

## Important APIs and Data Structures

- `CHANSEL_2G()` and `CHANSEL_5G()` compute channel selector values from frequency using `CHANSEL_DIV`.
- `AR_PHY_BASE` and `AR_PHY(_n)` define PHY register addressing.
- TX gain/control masks include `AR_PHY_TX_PWRCTRL_TX_GAIN_TAB_MAX`, `AR_PHY_TX_GAIN_CLC`, and `AR_PHY_TX_GAIN`.
- CLC masks include `AR_PHY_CLC_TBL1`, `AR_PHY_CLC_I0`, and `AR_PHY_CLC_Q0`.
- Antenna and chain constants include `ANTSWAP_AB`, `REDUCE_CHAIN_0`, and `REDUCE_CHAIN_1`.
- PLL definitions include `AR_PHY_PLL_CONTROL` and `AR_PHY_PLL_MODE`.
- `enum ath9k_ant_div_comb_lna_conf` defines LNA selection combinations for antenna diversity.

## Control Flow

This header has no runtime control flow. It supplies formulas and constants used by PHY, calibration, channel, RF, and antenna-diversity code elsewhere in ath9k.

## Dependencies

`phy.h` is self-contained and only relies on standard preprocessor arithmetic and enum syntax. Its definitions are intended to be included by ath9k hardware code that provides register read/write macros and chip-specific logic.

## Integration Points

- Channel setup code can use `CHANSEL_2G()` and `CHANSEL_5G()` for register programming.
- Calibration and TX power code can use TX gain and CLC masks.
- Antenna diversity code can use `ath9k_ant_div_comb_lna_conf` and antenna swap constants.
- PLL workaround and hardware init code can reference PLL register addresses.

## Risks

- Register offsets and bit masks must match hardware; errors here create silent PHY misconfiguration.
- Channel selector formulas are integer arithmetic and depend on the expected hardware scale.
- Antenna diversity enum ordering is a hardware/software contract with code that writes LNA configuration values.

## Test and Build Signals

Build signals are inclusion by ath9k hardware source files without macro conflicts. Runtime signals are indirect: successful channel tuning, stable TX gain behavior, correct antenna diversity decisions, and PLL-related code accessing the expected registers.
