# Research: sources/linux/drivers/net/wireless/ath/carl9170/phy.h

## Purpose

`phy.h` defines the CARL9170 PHY register map and bitfield masks used by `phy.c` and MAC/diagnostic paths. It names baseband, RF control, AGC, CCA, timing, radar, spur, chain, calibration, gain, power, and noise-floor registers.

## Important APIs and data structures

- `AR9170_PHY_REG_BASE` and `AR9170_PHY_REG(_n)` define the PHY register address space.
- Core control registers include `AR9170_PHY_REG_TEST`, `AR9170_PHY_REG_TURBO`, `AR9170_PHY_REG_ACTIVE`, and `AR9170_PHY_REG_MODE`.
- Timing and calibration macros cover delta-slope fields, IQ correction, half-GI, ADC/DC calibration, chain masks, and calibration measurement registers.
- RF and gain macros cover `RF_CTL*`, `RXGAIN`, `GAIN_2GHZ`, switch-chain/common registers, and RF bus request/grant.
- CCA/noise macros include `AR9170_PHY_REG_CCA`, `AR9170_PHY_REG_EXT_CCA`, per-chain CCA registers, and min-power bitfields.
- Power-control macros define TX rate power registers, TPCRG fields, PD gain boundaries, heavy clip, XPA config, and per-chain power-control registers.

## Control flow

This header has no runtime control flow. `phy.c` uses the constants to write base PHY tables, overlay EEPROM modal settings, program RF bank controls, set HT/dynamic 20/40 mode, fill calibration tables, read CCA noise, and program power-control registers. `hw.h` bitfield helpers operate on masks and `_S` shifts declared here.

## Dependencies

- Depends on Linux integer/bit macro availability through inclusion context.
- Assumes register addresses and bitfields match the AR9170/AR5416-derived PHY hardware.
- Several register families use calculated per-chain offsets, such as `AR9170_PHY_REG_TIMING_CTRL4(_i)` and `AR9170_PHY_REG_NEW_ADC_DC_GAIN_CORR(_i)`.

## Integration points

- `phy.c` is the primary consumer.
- `debug.c` and survey paths indirectly depend on the CCA/noise definitions used by `carl9170_get_noisefloor()`.
- `mac.c` and `main.c` depend on PHY-derived power/noise behavior even though they rarely include this header directly.
- Register definitions complement broader hardware constants in `hw.h`.

## Risks

- Bitfield mask/shift mistakes silently misprogram analog/RF state.
- One macro definition, `AR9170_PHY_REG_CAL_MEAS_1(_i)`, contains an unusual escaped expression form; it currently compiles in context but should be handled carefully if reformatted.
- Many constants are hardware-specific and undocumented; removing or renaming apparently unused values may break future debug or calibration work.
- Chain numbering uses chain 0 and chain 2 naming, matching hardware convention rather than dense software indexes.

## Test and build signals

- Compile-time coverage comes from `phy.c` and any debug paths using these macros.
- Runtime validation is through successful PHY initialization, channel changes, noise-floor reads, HT20/HT40 operation, TX power behavior, and absence of RF/PHY restart storms.
- Hardware register dumps via debugfs can confirm that fields defined here are being programmed as expected.
