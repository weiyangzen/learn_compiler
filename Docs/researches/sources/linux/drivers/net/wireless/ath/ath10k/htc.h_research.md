# Research: sources/linux/drivers/net/wireless/ath/ath10k/htc.h

## Purpose

This header defines the HTC protocol wire format and host-side HTC state used by ath10k. It documents the HTC framing model, declares control messages and trailer records, enumerates service and endpoint IDs, and exposes the HTC API used by higher layers and HIF callbacks.

## Important APIs/data structures

- `struct ath10k_htc_hdr` is the 4-byte aligned HTC frame header with endpoint ID, flags, payload/trailer length, sequence/control bytes, and padding.
- Message structs under `struct ath10k_htc_msg` describe READY, CONNECT_SERVICE, CONNECT_SERVICE_RESP, and SETUP_COMPLETE_EXT control payloads.
- Trailer record structs describe credit reports, lookahead reports, and lookahead bundles.
- `enum ath10k_htc_svc_id` maps WMI, HTT, log, NMI, control, and raw stream services into HTC service IDs.
- `enum ath10k_htc_ep_id` defines endpoint 0 through endpoint 8 plus unused/count values.
- `struct ath10k_htc_ep_ops` provides per-endpoint TX completion, RX completion, and credit callbacks.
- `struct ath10k_htc_ep` stores endpoint service binding, pipe IDs, message limits, credit state, callbacks, and HL bundle queues.
- `struct ath10k_htc` stores global HTC state, endpoint table, TX lock, control response buffer/completion, total target credits, credit size, and bundle limits.
- Public APIs include HTC init/start/wait/connect/send, HL send/stop, skb allocation, completion handlers, notification, and trailer processing.

## Control flow

The header encodes HTC startup as a control endpoint connection, target READY wait, service connection, setup-complete send, and endpoint traffic. TX packets are generally `htc_hdr + payload`. RX packets may append a trailer; trailer records can return credits and lookahead metadata before the payload is dispatched upward. `ath10k_htc_get_bundle_count()` decodes bundled receive counts from HTC flags, including extended count bits when firmware supports more than 16 bundled messages.

## Dependencies

The header uses Linux kernel list, sk_buff, timer, bitfield, and bug helpers. It forward-declares `struct ath10k` and relies on service users to provide callbacks. It is consumed by HTC implementation, HTT, WMI, HIF-facing completion paths, and other ath10k core code.

## Integration points

HTT connects through `ATH10K_HTC_SVC_ID_HTT_DATA_MSG`; WMI uses the WMI control/data service IDs. HIF pipe mapping consumes service IDs and returns endpoint pipe IDs. Endpoint callbacks bridge HTC frames into HTT/WMI receive handlers and TX completion handlers. High-latency devices use the endpoint bundle queues and setup helper declared here.

## Risks

Most protocol structs are `__packed` and tied to firmware ABI, so field ordering, sizes, alignment, and endian annotations must not change casually. Endpoint IDs and service IDs are firmware-visible contracts. Trailer length semantics are subtle because HTC header length includes payload plus trailer, not payload alone. Bundle-count flag decoding depends on the target's advertised maximum bundled messages.

## Test/build signals

Build signals include structure layout compatibility for all HTC users and successful compilation of endpoint callbacks. Runtime signals include valid READY and connect-service message parsing, correct HIF pipe mapping by service ID, successful endpoint RX/TX dispatch, and absence of invalid endpoint/trailer warnings under normal traffic.
