# Research: sources/linux/drivers/net/wireless/ath/ath11k/htc.h

## Purpose
`htc.h` defines the host-target communications protocol structures, constants, endpoint model, service ids, callbacks, and public APIs for ath11k HTC. It is the contract used by `htc.c` and service clients such as WMI/HTT to negotiate services and exchange endpoint traffic.

## Important APIs/Data Structures
The header defines HTC header bitfields for endpoint id, flags, payload length, control bytes, service messages, READY messages, service responses, and setup-complete messages. `struct ath11k_htc_hdr` is the packed per-packet HTC header. Message ids are enumerated in `enum ath11k_htc_msg_id`, and protocol versions in `enum ath11k_htc_version`.

Service connection definitions include `enum ath11k_htc_svc_gid`, `enum ath11k_htc_svc_id`, `enum ath11k_htc_conn_flags`, `enum ath11k_htc_conn_svc_status`, `struct ath11k_htc_svc_conn_req`, and `struct ath11k_htc_svc_conn_resp`. Endpoint ids are defined by `enum ath11k_htc_ep_id`.

Endpoint and HTC state are represented by `struct ath11k_htc_ep` and `struct ath11k_htc`. Endpoint state includes service id, callbacks, queue depth, max message size, CE pipe ids, sequence number, credits, and credit-flow enablement. HTC global state includes the base device pointer, endpoint array, TX lock, control response buffer/completion, total credits, per-service credit allocation table, target credit size, and WMI endpoint count.

Public function prototypes cover initialization, target wait, start, service connection, send, skb allocation, and completion handlers.

## Control Flow
The header describes a service lifecycle: initialize HTC, wait for target READY, connect services by service id, map them to endpoints/pipes, start HTC setup complete, and then send/receive endpoint packets. TX and RX endpoint callbacks are installed through `ath11k_htc_ep_ops`. Credit reports are delivered as HTC trailer records and update endpoint credits before clients are notified through `ep_tx_credits`.

## Dependencies
The header includes kernel list, bug, skb, timer, and kernel headers, and forward declares `struct ath11k_base`. It relies on Linux bitfield macros, completion/spinlock-related types through included core dependencies, `sk_buff`, and fixed-width integer types.

## Integration Points
`htc.c` implements the API and state transitions declared here. WMI, HTT, NMI, IPA, and pktlog clients use service ids and endpoint callbacks to bind to firmware services. CE completion code calls HTC TX/RX completion handlers. HIF maps HTC service ids to physical CE pipes during service connection.

## Risks
HTC packet and control-message structures are packed protocol ABI; bitfield changes must match firmware. Endpoint count and ids are small fixed values, so invalid endpoint handling is important. Credit-flow flags are negotiated per service and must match both hardware parameters and firmware expectations. Control message buffer sizes are fixed; oversized or malformed target responses must be rejected by implementation code.

## Test/Build Signals
Compile signals include all HTC clients seeing stable service ids, endpoint ids, and API signatures. Runtime validation includes target READY parsing, service connection responses, endpoint callback dispatch, credit report processing, setup-complete delivery, and suspend/wakeup message handling. Boot plus WMI command exchange is the minimum signal; sustained HTT data traffic validates non-control endpoints.
