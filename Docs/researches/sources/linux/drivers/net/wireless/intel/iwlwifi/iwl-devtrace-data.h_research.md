# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-data.h

## Purpose
This trace header defines data-heavy iwlwifi tracepoints for TX transfer-buffer payloads and RX frame payload tails. It allows device tracing to capture frame data while filtering less important traffic.

## Important APIs/Data Structures
Tracepoints are `iwlwifi_dev_tx_tb` and `iwlwifi_dev_rx_data`. `iwlwifi_dev_tx_tb` records device name, DMA physical address, and a dynamic data array only when `iwl_trace_data(skb)` permits tracing. `iwlwifi_dev_rx_data` records the RX buffer region from `start` to `len`.

## Control Flow
The tracepoint fast-assign blocks copy payload bytes into dynamic trace arrays. TX data capture is conditional on `iwl_trace_data`, which suppresses ordinary data while keeping important frames such as EAPOL out of the filtered path. RX data copies only if `start < len`.

## Dependencies
The file depends on Linux tracepoint infrastructure and helper macros/functions from `iwl-devtrace.h`, especially `DEV_ENTRY`, `DEV_ASSIGN`, and `iwl_trace_data`.

## Integration Points
It is included by `iwl-devtrace.h` and its tracepoints are created by `iwl-devtrace.c` when device tracing is enabled. RX tracing is invoked from `__trace_iwlwifi_dev_rx` for payload beyond the shortened header trace.

## Risks
Tracepoints can copy packet data into tracing buffers, so filtering is important for performance and privacy. `len - start` must not underflow; dynamic array sizing uses the expression directly, while fast assignment checks `start < len`, so callers should pass sane lengths.

## Test/Build Signals
Build with `CONFIG_IWLWIFI_DEVICE_TRACING`. Runtime checks should enable the tracepoints, verify TX filtering for ordinary data versus status/EAPOL-like frames, and verify RX data emission when `trace_len < len`.
