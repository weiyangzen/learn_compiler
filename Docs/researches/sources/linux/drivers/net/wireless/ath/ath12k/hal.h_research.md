# Research: sources/linux/drivers/net/wireless/ath/ath12k/hal.h

## Purpose
`hal.h` defines the ath12k hardware abstraction contract: SRNG ring IDs/types, descriptor enums, RX PPDU/status structures, buffer address layouts, hardware register/parameter structures, HAL operation callbacks, and public HAL helper APIs.

## Important APIs/data structures
Major structures include `hal_srng`, `hal_srng_params`, `hal_srng_config`, `ath12k_hal`, `hal_rx_mon_ppdu_info`, `hal_rx_desc_data`, `ath12k_buffer_addr`, `ath12k_hal_reo_cmd`, `ath12k_hw_hal_params`, `ath12k_hw_regs`, and `hal_ops`. Important enums cover ring IDs, ring types, ring direction, REO command/status, TCL encap, RX decap, encryption types, RX preamble/GI/BW/reception types, WBM release status, and return buffer managers.

## Control flow
This header describes how higher layers call into HAL: configure rings from `hal_srng_config`, begin/end ring access, read/write descriptor entries, encode REO commands, extract RX metadata, and delegate hardware-specific register or descriptor formats through `hal_ops`.

## Dependencies
It includes `hw.h` and relies on Linux/mac80211 radiotap and rate structures, DMA address types, endian helpers, and ath12k base/hardware definitions. It is mutually central with `hw.h`, so forward declarations and include ordering are important.

## Integration points
`hal.c` implements common APIs declared here. RX and monitor paths consume `hal_rx_desc_data` and `hal_rx_mon_ppdu_info`. TX uses TCL encap/encryption enums. Hardware parameter maps bind SoC-specific `hal_ops`, register tables, and descriptor sizes.

## Risks
This file is a shared ABI between generic datapath code and hardware-specific implementations. Field size, enum ordering, ring ID arithmetic, and callback signatures must remain consistent with firmware/hardware descriptors. The PPDU info structure is large and index-heavy, so bounds checks in users are essential.

## Test/build signals
Build catches most signature mismatches. Runtime signals include valid RX descriptor extraction, correct radiotap data, stable SRNG setup for every ring type, successful CE descriptor operation, and no out-of-range peer/rate/stat indexes under HE/EHT/MU traffic.
