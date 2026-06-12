# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/def.h

## Purpose
This header provides small RTL8723BE-specific constants shared by descriptor, hardware, and PHY code: channel-offset identifiers, chip/version bits, RX queue identity, TX queue selector values, and hardware rate codes.

## Important APIs/data structures
- Channel-offset constants define "don't care", lower, and upper primary-channel positions.
- Chip constants include `CHIP_8723B`, `NORMAL_CHIP`, `CHIP_VENDOR_SMIC`, and `EXT_VENDOR_ID`, used while deriving the hardware version.
- `RX_MPDU_QUEUE` identifies the RX ring index used by hardware initialization.
- `enum rtl_desc_qsel` maps software traffic classes and special traffic to firmware queue selector values (`QSLT_BK`, `QSLT_BE`, `QSLT_VI`, `QSLT_VO`, `QSLT_BEACON`, `QSLT_HIGH`, `QSLT_MGNT`, `QSLT_CMD`).
- `enum rtl_desc8723e_rate` assigns descriptor rate IDs for CCK, OFDM, and MCS0-MCS15 rates.

## Control flow
This file has no runtime flow. The constants are consumed by switch statements and bit assembly in descriptor fill, TX power programming, rate masks, and chip-version detection.

## Dependencies
It depends on the kernel `BIT` macro and common rtlwifi enum/type context from including files. It does not include other headers directly.

## Integration points
`hw.c` uses chip constants and `RX_MPDU_QUEUE`; `phy.c` uses descriptor rate constants for TX power tables; TRX code uses queue selectors and rate IDs to fill descriptors. The channel-offset constants are used by bandwidth/secondary-channel programming.

## Risks
These values are hardware ABI constants. A wrong queue selector can route frames to the wrong firmware queue, and a wrong rate enum can program incorrect TX power or rate masks. Chip bit definitions feed version detection, so mistakes can trigger inappropriate board/package behavior.

## Test/build signals
Compilation catches enum name mismatches but not semantic value errors. Runtime signals include correct traffic class behavior, stable RX ring setup, correct rate/TX-power selection, and chip-version logs matching the actual RTL8723B device.
