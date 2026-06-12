# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/mac.h

## Purpose
This header declares RTL8192C MAC helper APIs and shared RX descriptor/PHY-info layouts for the CU driver. It is the public MAC contract consumed by hardware initialization, TRX handling, and HAL registration.

## Important APIs/Data Structures
Important constants include `LLT_LAST_ENTRY_OF_TX_PKT_BUFFER`, `DRIVER_EARLY_INT_TIME`, and `BCN_DMA_ATIME_INT_TIME`. Declared APIs cover chip version, LLT, CAM keys, interrupt control, QoS, driver-info size, network type, EDCA, AMPDU, beacon max error, RDG, retry, fast EDCA, min spacing, TXDMA status, queue mapping, and RX signal translation. Structures include `struct rx_fwinfo_92c` and `struct rx_desc_92c`.

## Control Flow
No code executes in the header. Its declarations are used across bring-up: read chip version, initialize LLT, set MAC policy registers, then process RX PHY status through the declared translation function.

## Dependencies
The header depends on mac80211, rtlwifi, and CU enum/descriptor types supplied by include context. It also shares descriptor queue selection through `enum rtl_desc_qsel`.

## Integration Points
`hw.c`, `trx.c`, and `sw.c` include this header to call or register MAC helpers. The RX descriptor layout mirrors fields decoded in `trx.c` and `mac.c`.

## Risks
The descriptor structure must remain aligned with inline descriptor accessors and hardware layout. Prototype drift affects the HAL ops table and USB TRX implementation.

## Test/Build Signals
Compilation of `mac.c`, `hw.c`, `trx.c`, and `sw.c` validates the interface. Runtime signals include successful LLT setup, interrupt enable/disable, EDCA programming, and RX PHY status parsing.
