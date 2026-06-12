# Research: sources/linux/drivers/net/wireless/ath/ath9k/htc_hst.c

## Purpose

This file implements the host-side HTC protocol layer used by ath9k HTC devices. It wraps outgoing SKBs in HTC frame headers, connects firmware services to endpoints and USB pipes, performs setup/credit handshakes, dispatches TX completions and RX messages to endpoint callbacks, reports firmware panic messages, and allocates/deallocates the `struct htc_target` object.

## Important APIs/Data Structures

- `htc_issue_send()` prepends `struct htc_frame_hdr` and sends an SKB through the HIF `send` callback on the endpoint's uplink pipe.
- `htc_connect_service()` reserves a temporary endpoint slot, sends `HTC_MSG_CONNECT_SERVICE_ID`, waits for `cmd_wait`, and returns the firmware-assigned endpoint ID.
- `htc_init()` runs `htc_config_pipe_credits()` followed by `htc_setup_complete()`.
- `ath9k_htc_rx_msg()` parses incoming HTC frames, handles endpoint 0 control messages, trims trailers, reports firmware panics, and dispatches service data to registered RX callbacks.
- `ath9k_htc_txcompletion_cb()` handles setup completions specially and otherwise removes the HTC frame header before invoking endpoint TX callbacks.
- `ath9k_htc_hw_alloc()`, `ath9k_htc_hw_init()`, `ath9k_htc_hw_deinit()`, and `ath9k_htc_hw_free()` bridge the HIF layer to driver probe/disconnect.

## Control Flow

- Target allocation initializes completions, stores HIF handles, and assigns endpoint 0 to the HIF control pipes.
- When firmware sends `HTC_MSG_READY_ID` on endpoint 0, `htc_process_target_rdy()` stores credit size, reserves endpoint 0 for the control service, increments `tgt_ready`, and completes `target_wait`.
- Service connection maps the service ID to uplink/downlink pipes, sends a connect request on endpoint 0, waits for a response, validates the endpoint ID, copies the temporary endpoint metadata to the firmware-assigned endpoint, and completes the caller.
- HTC initialization sends a pipe-credit config message and a setup-complete message. Their send completions complete `cmd_wait` via `HTC_OP_CONFIG_PIPE_CREDITS` and `HTC_OP_START_WAIT` flags.
- RX message handling validates minimum lengths and endpoint ranges. Endpoint 0 messages are consumed by HTC control processing and freed; non-control messages are stripped of the HTC header and passed to endpoint callbacks, which then own the SKB.

## Dependencies

- Includes `htc.h`, which provides HTC protocol structures, service IDs, HIF operations, SKB control block definitions, driver probe/disconnect declarations, and USB pipe constants.
- Relies on the lower HIF implementation through `struct ath9k_htc_hif` callbacks: `send`, `start`, `stop`, and `sta_drain`.
- Relies on endpoint callbacks installed by `htc_drv_init.c` for WMI, TX, beacon, and RX delivery.
- Uses Linux completions, atomic counters, SKB manipulation, endian conversions, and device logging.

## Integration Points

- `ath9k_htc_probe_device()` waits on `target_wait` and then calls the service APIs in this file indirectly through `ath9k_init_htc_services()`.
- TX/RX data paths in `htc_drv_txrx.c` depend on this file to preserve endpoint IDs, strip HTC headers on completion/RX, and call endpoint callbacks with the right `txok` or RX SKB ownership semantics.
- WMI commands can use `htc_send_epid()` for explicit endpoint sends, while normal data TX uses `htc_send()` and the SKB control block endpoint.
- HIF USB code owns the actual USB pipe operations; this file maps HTC services onto those pipe IDs and provides start/stop/drain forwarding.

## Risks

- `htc_flags` and `cmd_wait` are shared by setup-credit and setup-complete waits. Overlapping control transactions would be unsafe; callers assume serial setup.
- Several timeout paths return without freeing the just-sent SKB because ownership has already moved to HIF; send-error paths free locally. Changes must preserve that ownership split.
- Endpoint connection uses a temporary slot selected from high endpoint numbers, then moves metadata to the firmware-returned endpoint. Incorrect cleanup can leave phantom service IDs and exhaust endpoints.
- RX length validation must occur before reading message IDs or panic payloads; truncated endpoint 0 frames are dropped through the invalid path.
- Trailer trimming uses `htc_hdr->control[0]` as trailer length; bad firmware values could trim incorrectly if not constrained by the surrounding length checks.

## Test/Build Signals

- Build signal: HTC frame/control structures must remain packed and endian-correct, and HIF callbacks must match the declared signatures.
- Probe signal: target-ready, service-connect, pipe-credit, and setup-complete handshakes should complete within `HZ`.
- Endpoint signal: WMI/control, beacon, CAB, UAPSD, management, and four data services should receive distinct firmware endpoint IDs and correct pipe mappings.
- TX/RX signal: HTC headers should be present on HIF sends, absent before endpoint TX callbacks, and absent before service RX callbacks.
- Fault signal: firmware panic endpoint `0x99`, bad endpoint IDs, short frames, and unknown control messages should be handled without leaking SKBs.
