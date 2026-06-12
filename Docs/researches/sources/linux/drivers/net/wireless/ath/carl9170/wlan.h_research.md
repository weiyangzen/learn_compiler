# Research: sources/linux/drivers/net/wireless/ath/carl9170/wlan.h

## Purpose
`wlan.h` defines the shared carl9170 firmware/driver RX and TX descriptor ABI. It contains rate, encryption, modulation, RX status/error, TX MAC/PHY control, superframe, RX frame, and queue constants used to pack and unpack data crossing the firmware boundary.

## Important APIs and Data Structures
Important data structures include firmware-side `ar9170_tx_hw_mac_control`, `ar9170_tx_hw_phy_control`, `carl9170_tx_superdesc`, `ar9170_tx_hwdesc`, `carl9170_tx_superframe`, driver-side `_ar9170_tx_hwdesc`, `_carl9170_tx_superdesc`, `_carl9170_tx_superframe`, `ar9170_rx_head`, `ar9170_rx_phystatus`, `ar9170_rx_macstatus`, and RX frame layout unions. The inline helper `ar9170_get_decrypt_type()` derives the RX encryption type from MAC status bytes.

## Control Flow
The header has no active control flow beyond the inline decrypt-type helper. Its bit masks guide control flow in `rx.c` and `tx.c`: RX code switches on modulation and MPDU status, while TX code sets MAC protection, encryption, queue, A-MPDU, and PHY rate fields before USB submission.

## Dependencies
It includes `fwcmd.h` and expects Linux/mac80211 types such as `__le16`, `__le32`, and `struct ieee80211_hdr` to be available in consumers. It is tightly coupled to carl9170 firmware layout, including packed and aligned descriptor sizes.

## Integration Points
`rx.c` consumes RX status constants and frame-tail/head sizes. `tx.c` pushes `_carl9170_tx_superframe` onto SKBs and fills the masks defined here. Firmware-side builds can use the `__CARL9170FW__` structures to keep descriptor layout consistent.

## Risks
This file is ABI-sensitive: changing packing, alignment, constants, or descriptor lengths can break firmware communication. There is a visible typo-like macro definition `AR9170_TX_PHY_BW` using `AR9170_TX_PHY_BW_SHIFT` while the file defines `AR9170_TX_PHY_BW_S`; compile coverage should catch whether an alias exists elsewhere. Queue mapping comments document hardware lockup risks when QoS and aggregation are mixed.

## Test and Build Signals
Build signals include `BUILD_BUG_ON()` checks in users such as `rx.c` and `tx.c` validating descriptor sizes. Runtime signals include correct rate/status decoding, successful encrypted RX/TX, A-MPDU operation, and absence of firmware descriptor parse failures.
