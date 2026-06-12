# Research: sources/linux/drivers/net/wireless/ath/ath10k/htt.c

## Purpose

This file implements shared HTT setup logic and hardware-specific RX descriptor operation tables. HTT is the host-target transport used for ath10k data-path messages above HTC. The file selects firmware message-type mappings, initializes HTT state, connects the HTT HTC service, verifies target HTT version, and sends the core setup messages needed before data traffic.

## Important APIs/data structures

- Firmware operation-version mapping arrays translate firmware-specific target-to-host message IDs into common `enum htt_t2h_msg_type` values for mainline, 10.x, TLV, and 10.4 firmware families.
- `qca988x_rx_desc_ops`, `qca99x0_rx_desc_ops`, and `wcn3990_rx_desc_ops` provide `struct ath10k_htt_rx_desc_ops` implementations for different RX descriptor layouts.
- QCA99x0 helpers expose L3 pad bytes and MSDU limit errors from v1 descriptor fields.
- WCN3990 helpers cast raw buffers to v2 descriptors, fill RX descriptor offset programming, and return typed substructure pointers.
- `ath10k_htt_connect()` connects `ATH10K_HTC_SVC_ID_HTT_DATA_MSG`, installs HTT endpoint callbacks, enables HL bundling when needed, and records whether HIF disables HTT TX completions.
- `ath10k_htt_init()` initializes HTT common fields, selects T2H mapping by firmware HTT op version, and installs TX/RX ops.
- `ath10k_htt_setup()` performs version request/verification, fragment descriptor bank configuration, RX ring configuration, and aggregation limit configuration.

## Control flow

During initialization, `ath10k_htt_init()` computes the TX prefetch length needed by target classification, chooses the firmware-specific T2H translation table from `ar->running_fw->fw_file.htt_op_version`, and delegates op-vector selection to `ath10k_htt_set_tx_ops()` and `ath10k_htt_set_rx_ops()`.

Connection builds an HTC service request with HTT TX completion, T2H RX handler, and endpoint-credit callbacks, then calls `ath10k_htc_connect_service()`. On high-latency devices it asks HTC to set up TX request bundling for the assigned endpoint. It then queries HIF for HTT TX completion behavior and adjusts HTC credit flow when completions are disabled.

Setup sends an HTT version request and waits up to three seconds for `target_version_received`, verifies major version 2 or 3, sends fragment descriptor bank configuration, sends RX ring configuration, and finally sends A-MSDU/A-MPDU aggregation limits.

## Dependencies

This file depends on `htt.h` for protocol definitions and op vectors, `core.h` for firmware and hardware parameters, `debug.h` for logging, and `hif.h`/HTC for transport integration. RX descriptor ops depend on RX descriptor definitions in `rx_desc.h` included through `htt.h`.

## Integration points

HTC invokes `ath10k_htt_htc_tx_complete()` and `ath10k_htt_htc_t2h_msg_handler()` for the HTT endpoint. HTT setup uses TX ops declared in `htt.h`, with implementations in other HTT TX files. RX ring configuration and descriptor ops are consumed by HTT RX code. Firmware metadata (`htt_op_version`) decides how raw T2H message IDs are interpreted by the receive path.

## Risks

Selecting the wrong T2H mapping table would misinterpret firmware messages. RX descriptor layout ops are hardware ABI-sensitive; incorrect offsets can break RX or crash firmware. Setup sequencing matters because fragment descriptor banks and RX rings must be configured before regular traffic. The version gate only permits major versions 2 and 3, so new firmware protocol majors require explicit support.

## Test/build signals

Build signals include successful references to all exported RX descriptor op tables and HTT setup APIs. Runtime signals include successful HTT HTC service connection, receipt of version confirmation before timeout, accepted HTT major version, successful fragment descriptor and RX ring setup commands, and no warnings from aggregation configuration.
