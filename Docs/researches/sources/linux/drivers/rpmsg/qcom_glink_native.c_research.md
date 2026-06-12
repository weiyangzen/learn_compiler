# Research: sources/linux/drivers/rpmsg/qcom_glink_native.c

## Purpose
Implements the Qualcomm GLINK native protocol as an RPMsg transport core over abstract RX/TX pipes supplied by platform-specific GLINK transports.

## Important APIs/Data Structures
`struct glink_msg` is the packed wire header. `struct qcom_glink` stores device, label, pipes, RX work queue, TX and IDR locks, local/remote channel IDRs, feature flags, intentless mode, TX waitqueue, and abort state. `struct glink_channel` represents a channel and embeds an RPMsg endpoint, channel IDs, intent IDRs, receive locks, completions, and intent request waitqueue. `struct glink_core_rx_intent` models local and remote RX buffers.

## Control Flow
Probe initializes state, reads the label, adds sysfs attributes, sends version negotiation, and registers an RPMsg control device. `qcom_glink_native_rx()` drains RX pipe messages, handling data and simple commands immediately while deferring version/open/close/intent-request messages to `rx_work`. Open handshakes allocate local and remote channel IDs, exchange OPEN/OPEN_ACK, and register RPMsg devices for remote-created channels. Send selects or requests a remote intent unless in intentless mode, fragments large packets, writes GLINK TX_DATA commands, and kicks the TX pipe. Receive assembles fragments into an intent buffer, calls the endpoint callback, and sends RX_DONE or frees buffers. Remove cancels RX work, aborts TX, wakes waiters, unregisters child devices, releases channels, and destroys IDRs.

## Dependencies
Depends on RPMsg core/internal APIs, IDR, spinlocks, completions, waitqueues, workqueues, tracepoints, OF child matching, mailbox headers, and the `qcom_glink_pipe` operations from the local header.

## Integration Points
Exports `qcom_glink_native_probe()`, `qcom_glink_native_rx()`, and `qcom_glink_native_remove()` to GLINK pipe providers. Registers RPMsg devices and control devices, matches child DT nodes via `qcom,glink-channels`, and exposes `rpmsg_name` sysfs attribute.

## Risks
The protocol is concurrency-sensitive: TX waits depend on read notifications and wakeups; channel lifetime depends on paired local/remote IDR references; intent request waits must be aborted during removal. Malformed remote commands can target unknown channel or intent IDs. In intentless mode, allocation and RX_DONE behavior differ substantially from intent-based flow.

## Test/Build Signals
Build requires GLINK trace/header support and RPMsg core. Runtime signals include version negotiation, channel open/close handshakes, intent advertisement/request, fragmented TX/RX delivery, flow-control signal callbacks, and clean removal without stuck waiters.
