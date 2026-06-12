# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_radio.h

## Purpose
This header centralizes radio register addresses, bit masks, and control constants for Broadcom radio cores used by the PHY driver, especially 2055 and 2057-family radios.

## Important APIs/Data Structures
- Defines generic radio constants such as `RADIO_IDCODE`, `RADIO_DEFAULT_CORE`, `RADIO_2055_READ_OFF`, and `RADIO_2057_READ_OFF`.
- Defines RX/TX control bit masks such as `RXC0_RSSI_RST`, `RXC0_MODE_RSSI`, `TXC0_TSSI_EN`, and `TXC1_PA_GAIN_MASK`.
- Defines extensive `RADIO_2055_*` register addresses for spare, power-down, PLL, VCO, local-generator, RX, TX, RSSI, calibration, and core-specific controls.
- Defines `RADIO_2057_*` and `RADIO_2057v7_*` register addresses for later radio revisions, including PLL, TX/RX path, RSSI, TSSI, AFE, override, and RCCAL registers.
- Provides mask/shift constants for calibration and analog control fields, including RSSI VCM fields and `RADIO_2057_VCM_MASK`.

## Control Flow
The header has no runtime control flow. Its constants are consumed by radio initialization, calibration, tuning, and register access code elsewhere in the PHY driver.

## Dependencies
- The file is self-contained apart from its include guard and does not include other headers.
- It depends on hardware register maps remaining aligned with the Broadcom radio revisions named in the macros.

## Integration Points
- Included by common, LCN, and N PHY code that programs radio registers.
- Register constants pair with low-level radio read/write helpers and with channel/radio initialization tables in PHY implementation files.
- Read-offset constants distinguish normal register addresses from read-address encodings for specific radio families.

## Risks
- The large macro-only register map has no type safety; using a 2055 address against a 2057 path, or the wrong core-specific register, can silently program the wrong hardware field.
- Numeric constants encode hardware contracts and are difficult to validate by inspection.
- Core 0/core 1 address groups are repetitive, so copy/paste drift is a maintenance risk.
- Revision-specific constants such as `RADIO_2057v7_*` must be gated by callers that know the active radio revision.

## Test/Build Signals
- Most mistakes compile successfully because the file only defines macros; runtime radio bring-up, calibration, and channel tuning are the meaningful validation paths.
- Include-guard and macro syntax issues would fail normal driver compilation.
- Hardware smoke signals include successful radio ID reads, PLL/VCO/RCCAL completion, stable RSSI/TSSI readings, and correct TX/RX behavior after initialization.
