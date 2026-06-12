# Research: sources/linux/drivers/net/wireless/ath/ath9k/htc_hst.h

## Purpose

This header defines the ath9k HTC host protocol contract. It declares HIF transport hooks, endpoint IDs, HTC wire-format headers and control messages, endpoint callback storage, target state, HTC service IDs, service connection request/response formats, status codes, and the public host HTC APIs used by USB/HIF, WMI, and ath9k HTC driver code.

## Important APIs/Data Structures

- `struct ath9k_htc_hif` abstracts the lower transport with control pipe IDs and `start`, `stop`, `sta_drain`, and `send` callbacks.
- `enum htc_endpoint_id` defines endpoint values, with endpoint 0 reserved for control and `ENDPOINT_MAX` sized for endpoint arrays.
- `struct htc_frame_hdr` is the packed per-frame HTC header containing endpoint ID, flags, payload length, and four control bytes.
- `struct htc_endpoint` stores a service ID, endpoint callbacks, queue/message limits, and uplink/downlink pipe IDs.
- `struct htc_target` stores transport handles, endpoint table, completions, selected connection-response endpoint, credit settings, flags, and target-ready state.
- Service IDs include WMI control, beacon, CAB, UAPSD, management, and VO/VI/BE/BK data services.
- Public APIs include `htc_init()`, `htc_connect_service()`, `htc_send()`, `htc_send_epid()`, `htc_start()`, `htc_stop()`, `htc_sta_drain()`, RX/TX completion entry points, and target allocation/init/deinit/free helpers.

## Control Flow

- A HIF implementation allocates a `struct htc_target` with `ath9k_htc_hw_alloc()`, then firmware readiness and service connection fill in `target->endpoint[]`.
- Service users populate `struct htc_service_connreq` with a service ID and callbacks; the host layer returns the connected endpoint ID and stores those callbacks in the endpoint table.
- Outgoing SKBs are sent through `htc_send()` when their control block already names an endpoint, or through `htc_send_epid()` when the caller supplies the endpoint explicitly.
- Incoming HIF RX and TX completion events enter `ath9k_htc_rx_msg()` and `ath9k_htc_txcompletion_cb()`, which dispatch by the endpoint/callback data declared here.

## Dependencies

- Forward-declares `struct ath9k_htc_priv`, `struct htc_target`, and `struct ath9k_htc_tx_ctl`; actual definitions come from the broader HTC driver headers.
- Uses kernel types such as `struct list_head`, `struct sk_buff`, `struct completion`, `atomic_t`, `struct device`, and fixed-width/endian integer types.
- Depends on service group constants and wire-format values matching the target firmware HTC protocol.
- Depends on USB/HIF pipe constants used by `htc_hst.c` and the lower USB transport.

## Integration Points

- `htc_drv_init.c` uses service IDs and `htc_connect_service()` declarations to bind firmware services and store endpoint IDs in driver private state.
- `htc_drv_txrx.c` uses endpoint IDs and `struct htc_frame_hdr` sizing indirectly through headroom and send/receive paths.
- HIF USB code uses `struct ath9k_htc_hif` and the target allocation/init/deinit functions to connect device discovery to ath9k HTC probe/disconnect.
- WMI code uses control-service endpoints and HTC send APIs for command transport.

## Risks

- The packed wire structures must not gain padding; any layout change breaks firmware communication.
- `ENDPOINT_UNUSED` is `-1` while endpoint IDs are otherwise used as array indexes; validation before indexing is mandatory.
- Service ID definitions must stay synchronized with firmware; swapping VO/VI/BE/BK service numbers would silently route traffic to the wrong endpoint.
- `HTC_CONTROL_BUFFER_SIZE` and `HTC_MAX_CONTROL_MESSAGE_LENGTH` constrain control message allocation and must cover all control payloads used by the host.
- Callback ownership is implicit: RX callbacks consume SKBs, TX callbacks receive SKBs after HTC headers are stripped, and no-callback paths free them.

## Test/Build Signals

- Build signal: all users should see consistent declarations for HIF callbacks and HTC APIs, with no duplicate endpoint/service definitions.
- Wire signal: `sizeof(struct htc_frame_hdr)` and control message sizes should match firmware expectations and the length checks in `htc_hst.c`.
- Probe signal: all service IDs should connect to valid endpoint IDs greater than endpoint 0 and less than `ENDPOINT_MAX`.
- Runtime signal: data, management, beacon, and WMI callbacks should be invoked only for their registered endpoints.
- Fault signal: invalid endpoint IDs and `ENDPOINT_UNUSED` values should be rejected by implementation code before endpoint table indexing.
