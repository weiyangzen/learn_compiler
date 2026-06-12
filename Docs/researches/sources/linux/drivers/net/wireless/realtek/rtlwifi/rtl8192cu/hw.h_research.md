# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/hw.h

## Purpose
This header defines RTL8192CU hardware constants and the public hardware-control API used by the USB HAL registration. It captures queue page sizing, board type encoding, and prototypes for initialization, register access, firmware commands, and rate updates.

## Important APIs/Data Structures
Important constants include `H2C_RA_MASK`, `LLT_LAST_ENTRY_OF_TX_PKT_BUFFER`, `RX_PAGE_SIZE_REG_VALUE`, `TX_TOTAL_PAGE_NUMBER`, `TX_PAGE_BOUNDARY`, chip-A/chip-B queue page allocations, WMM page allocations, `BOARD_TYPE_*`, `IS_HIGHT_PA`, and `RTL92C_DRIVER_INFO_SIZE`. `enum _BOARD_TYPE_8192CUSB` names board and high-power variants. Prototypes expose the main functions implemented in `hw.c`.

## Control Flow
The header has no executable flow. Its constants guide `hw.c` initialization decisions for LLT boundaries, page reservation, board-specific PHY table selection, and driver-info size programming.

## Dependencies
The prototypes depend on mac80211 types such as `struct ieee80211_hw`, `struct ieee80211_sta`, and `enum nl80211_iftype`. Firmware command prototypes connect to shared RTL8192C firmware helpers.

## Integration Points
`sw.c` uses the prototypes through HAL callback registration. `hw.c` consumes the constants directly. PHY and firmware helpers use declarations for MAC config, H2C commands, and rate-table updates.

## Risks
Queue page constants are hardware-sensitive and interact with USB endpoint mapping. The high-power board predicate selects different PHY/RF/AGC tables; incorrect board-type bits can apply the wrong calibration data.

## Test/Build Signals
Compilation of `hw.c` and `sw.c` verifies declarations. Runtime validation should cover normal and high-power boards, one/two/three endpoint devices, chip-A/chip-B queue allocation, and firmware H2C rate updates.
