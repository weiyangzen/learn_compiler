# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/dp_rx.h

## Purpose
This header declares Wi-Fi 7 RX datapath operations used by the datapath architecture ops table, interrupt service code, peer management, key management, and hardware setup.

## Important APIs and Data Structures
- RX ring processors: `ath12k_wifi7_dp_rx_process()`, `ath12k_wifi7_dp_rx_process_err()`, and `ath12k_wifi7_dp_rx_process_wbm_err()`.
- REO helpers: `ath12k_wifi7_dp_reo_cmd_send()`, `ath12k_wifi7_dp_reo_cache_flush()`, `ath12k_wifi7_peer_rx_tid_reo_update()`, and `ath12k_wifi7_dp_rx_process_reo_status()`.
- TID and queue helpers: `ath12k_wifi7_dp_rx_assign_reoq()`, `ath12k_wifi7_dp_rx_peer_tid_delete()`, `ath12k_wifi7_dp_rx_tid_delete_handler()`, qref setup/reset, and fragment cleanup.
- Chip RXDMA filter setup functions for QCN9274, WCN7850, and QCC2072.
- `ath12k_wifi7_dp_rxdesc_mpdu_valid()` validates RX descriptor MPDU tags.

## Control Flow
The header itself has no runtime control flow. It exposes the operations that `dp.c` and common ath12k layers call during RX NAPI service, peer/TID lifecycle changes, and hardware configuration.

## Dependencies
The header includes common ath12k core/RX definitions and Wi-Fi 7 HAL RX descriptor definitions. It forward declares `struct ath12k_hal_reo_cmd`.

## Integration Points
`dp.c` installs several of these functions into `ath12k_dp_arch_ops`; interrupt service code calls the ring processors; peer and key code call REO/TID helpers; chip setup code calls RXDMA filter configuration.

## Risks
The header exposes many cross-layer operations, so signature drift can break multiple subsystems. Several functions require locks or RCU context in the implementation; callers must respect those implicit contracts.

## Test and Build Signals
Build validation should include all callers of the architecture ops table. Runtime validation should cover normal RX, RX errors, peer/TID setup and deletion, REO command status callbacks, and chip-specific RXDMA filter programming.
