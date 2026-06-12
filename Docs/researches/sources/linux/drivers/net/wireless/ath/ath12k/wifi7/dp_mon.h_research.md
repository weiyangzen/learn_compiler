# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/dp_mon.h

## Purpose
This header declares Wi-Fi 7 monitor datapath entry points for RX/TX monitor ring processing and TX monitor status parsing.

## Important APIs and Data Structures
- `ath12k_wifi7_dp_mon_process_ring()` processes a monitor SRNG for a mac id, NAPI budget, and monitor mode.
- `ath12k_wifi7_dp_mon_tx_parse_mon_status()` parses TX monitor status for a PPDU id.
- The prototypes use `struct ath12k_dp`, `struct ath12k_pdev_dp`, `struct ath12k_mon_data`, `struct sk_buff`, `struct napi_struct`, and `enum dp_monitor_mode`.

## Control Flow
The header has no runtime control flow.

## Dependencies
The header includes `hw.h` and forward declares `enum dp_monitor_mode`. The implementation depends on monitor and HAL definitions in `dp_mon.c`.

## Integration Points
Wi-Fi 7 datapath service code includes this header to dispatch monitor rings. Other monitor code can call the TX status parser when TX monitor TLVs are encountered.

## Risks
The exported interface exposes budget and monitor mode directly, so callers must pass the correct mode for RX monitor destination versus TX monitor destination. The TX parser returns `enum hal_rx_mon_status`, so callers must handle error-like negative values and normal HAL status values carefully.

## Test and Build Signals
Successful compile validates function signatures against `dp.c` and monitor consumers. Runtime monitor tests should confirm the same entry point handles RX status, RX destination, and TX destination paths as selected by caller-provided mode.
