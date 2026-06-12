# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9002_phy.h

## Purpose

This header defines the AR9002 PHY register map, bit masks, shift constants, helper address macros, spectral scan fields, antenna-diversity fields, spur-mitigation fields, TX power-control fields, and revision-specific CCA/noise-floor limits used by the AR9002 ath9k PHY implementation.

## Important APIs/Data Structures

- There are no functions or structs; the API is a set of `#define` constants protected by `AR9002_PHY_H`.
- Register address macros cover baseband/PHY blocks such as `AR_PHY_TEST`, `AR_PHY_TURBO`, `AR_PHY_SYNTH_CONTROL`, `AR_PHY_SPECTRAL_SCAN`, `AR_PHY_TIMING_CTRL4(_i)`, `AR_PHY_TIMING11`, `AR_PHY_MULTICHAIN_GAIN_CTL`, CCK registers, TX power-control registers, and per-chain CCA registers.
- Bitfield mask/shift pairs follow the local convention `FIELD` and `FIELD_S`, allowing callers to use `MS()` and `SM()` helpers.
- Indexed register macros such as `AR_PHY_TIMING_CTRL4(_i)`, `AR_PHY_NEW_ADC_DC_GAIN_CORR(_i)`, and `AR_PHY_CAL_MEAS_*(_i)` encode per-chain or per-block register spacing.
- Noise-floor constants group nominal/min/max CCA values by chip family: 5416, 9280, 9285, 9271, and 9287.

## Control Flow

This header has no executable control flow. It influences control flow in users by making feature-specific register tests and writes readable. For example, `ar9002_phy.c` uses spectral scan masks to configure/trigger/wait on scans, antenna-diversity masks to update `AR_PHY_MULTICHAIN_GAIN_CTL`, spur masks to program mitigation registers, and CCA masks plus noise-floor constants to extract and validate calibration readings.

## Dependencies

- The constants are consumed by C files that provide register IO helpers such as `REG_READ`, `REG_WRITE`, `REG_SET_BIT`, `REG_CLR_BIT`, `REG_RMW_FIELD`, and bitfield helpers `MS` and `SM`.
- The file assumes AR9002 register layout semantics from Atheros hardware; it does not include other headers or validate values.
- Many constants correspond directly to register addresses used in init-value tables from `ar9002_initvals.h`, so both files must remain consistent.

## Integration Points

- `ar9002_phy.c` is the direct consumer for channel synthesis, spur mitigation, OLC setup, PLL/noise-floor operations, antenna combining, BT antenna diversity, spectral scan, and TX99.
- Other ath9k PHY/calibration and initialization paths can include this header to address AR9002-specific registers without duplicating numeric literals.
- Init tables in `ar9002_initvals.h` write many addresses defined here, while runtime code uses the masks/shifts here to alter selected fields after bulk initialization.
- The noise-floor constants feed `ar9002_hw_set_nf_limits()` and therefore the larger calibration/ANI health checks.

## Risks

- Mask and shift pairs are low-level ABI with the hardware. A wrong mask, shift, or address silently corrupts unrelated PHY fields.
- Some registers share addresses or are revision-sensitive, such as sleep/synth/cal mode aliases and AR9280-specific CCA field widths. Callers must select the constant appropriate to the chip family.
- Indexed macros bake in a `<< 12` register stride. Using the wrong index or assuming a different stride would target another chain or block.
- The header contains many similarly named fields for primary/extension and chain 0/1/2 CCA. Mixing them can produce plausible but incorrect noise-floor readings.
- Since all definitions are preprocessor macros, there is no type checking for register class, field width, or signedness.

## Test/Build Signals

- Build signal: successful compilation of AR9002 PHY users confirms macro names, guard structure, and integer literal syntax.
- Static signal: callers should consistently use matching `_S` shift constants with their masks and avoid hard-coded duplicate values.
- Runtime signal: channel tuning, spectral scan, spur mitigation, antenna diversity, noise-floor calibration, and TX power control are indirect validations of the register definitions.
- Regression signal: failures localized to one PHY feature often point to a wrong constant family, such as spectral count fields, antenna-diversity masks, CCA extraction masks, or spur timing masks.
