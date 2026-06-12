# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_tx.h

## Purpose
This header declares Wi-Fi 7 TX HAL metadata, TX status structures, TX monitor/FES descriptor layouts, bank configuration masks, and the public TX helper functions used by datapath and chip-specific HAL code.

## Important APIs/data structures
`struct hal_tx_info` is the software-side input to TX descriptor construction. It carries descriptor type, encap/encrypt type, DMA address, data length, offsets, TID, ring/RBM IDs, vdev/LMAC IDs, address search metadata, DSCP/TID table index, mesh enable state, and bank ID.

`struct hal_tx_status` is the parsed TX completion/status shape, including release source, completion reason, ACK RSSI, flags, PPDU ID, try count, TID, peer ID, packet type, SGI, bandwidth, MCS, tones, and OFDMA state. The remaining packed structs model PHY descriptors, FES protection/user/start/end status, queue extension, FES setup, PPDU setup, and TX bank configuration fields.

## Control flow
The header has no runtime flow. It defines the data contract consumed by TX descriptor setup and completion parsing: TX code populates `hal_tx_info`, HAL code packs it into TCL descriptors, hardware posts WBM/FES/PHY status, and status parsing writes into `hal_tx_status`.

## Dependencies
It includes `../mac.h` and `hal_desc.h`, so it depends on ath12k MAC types, HAL descriptor definitions, Linux packed/endian integer types, and hardware enum definitions such as `enum hal_tcl_desc_type`, `enum hal_encrypt_type`, and `enum hal_wbm_tqm_rel_reason`.

## Integration points
`hal_tx.c` implements two of the declared helpers. `hal_wcn7850.c` wires DSCP/TID and bank-register helpers into `struct hal_ops`. Datapath TX code outside this file set uses `struct hal_tx_info` and `ath12k_wifi7_hal_tx_cmd_desc_setup()` to enqueue SW2TCL descriptors.

## Risks
The comments note TODOs around whether these structures duplicate existing descriptor abstractions. Field comments for `flags0`/`flags1` appear to reference `INFO1`/`INFO2`, while `hal_tx.c` writes them into `info2`/`info3`; this is likely documentation drift rather than code failure but can mislead maintainers. Hardware bank configuration masks must remain synchronized with target firmware expectations.

## Test/build signals
Compiler coverage validates struct references and masks. TX path testing should include normal data, QoS mapping, encrypted frames, mesh or address-search cases if enabled, and TX completion/rate-stat reporting.
