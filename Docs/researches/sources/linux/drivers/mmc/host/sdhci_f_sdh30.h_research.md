# Research: sources/linux/drivers/mmc/host/sdhci_f_sdh30.h

## Purpose

This header defines the F_SDH30 vendor-specific register offsets and bit fields used by `sdhci_f_sdh30.c`. It extends the standard SDHCI register space with AHB configuration, tuning, IO voltage control, eMMC reset/HS200 controls, forced card insert, and minimum clock constants.

## Important APIs and Data Structures

There are no functions or structures. Important constants are:

- `F_SDH30_AHB_CONFIG` and bits for endian mode, bus lock, single access, and INCR4/8/16 burst support.
- `F_SDH30_TUNING_SETTING` and `F_SDH30_CMD_CHK_DIS` for tuning-related command checking control.
- `F_SDH30_IO_CONTROL2`, `F_SDH30_CRES_O_DN`, and `F_SDH30_MSEL_O_1_8` for soft 1.8 V switching.
- `F_SDH30_ESD_CONTROL`, including `F_SDH30_EMMC_RST`, `F_SDH30_CMD_DAT_DELAY`, and `F_SDH30_EMMC_HS200`.
- `F_SDH30_TEST` and `F_SDH30_FORCE_CARD_INSERT` for nonremovable card-present forcing.
- `F_SDH30_MIN_CLOCK`, set to 400 kHz.

## Control Flow

The header has no standalone control flow. Its constants are used during probe to initialize AHB and eMMC reset state, during reset to optionally enable command/data delay and force card insertion, during voltage switching to select 1.8 V and HS200 behavior, and by `get_min_clock` to advertise the controller's minimum clock.

## Dependencies

The constants assume Linux `BIT()` is available through the including C file's headers. They are meaningful only with the F_SDH30 SDHCI vendor register layout and the generic SDHCI accessors used by the companion driver.

## Integration Points

This file integrates exclusively with `sdhci_f_sdh30.c`. It keeps vendor register definitions out of the C file so the driver logic can use named bits while still relying on generic `sdhci_readl/writel/readw/writew()` accessors.

## Risks

Incorrect offsets or bit definitions would directly corrupt vendor register programming. Since these registers live beyond the standard SDHCI area, they may vary by SoC revision; adding new hardware support must confirm compatibility before reusing the same constants. The forced-card and HS200 bits alter core-visible behavior, so mistakes can cause false card presence or unstable high-speed modes.

## Test/Build Signals

Build signal is successful compilation of `sdhci_f_sdh30.c`. Runtime signals are indirect: vendor AHB setup succeeds, eMMC reset toggles correctly, voltage switching reaches 1.8 V modes, command/data delay property has the intended effect, and nonremovable devices enumerate when forced card insert is needed.
