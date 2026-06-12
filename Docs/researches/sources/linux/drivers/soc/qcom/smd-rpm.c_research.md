# Research: sources/linux/drivers/soc/qcom/smd-rpm.c

## Purpose
`smd-rpm.c` implements the legacy Qualcomm RPM transport over SMD/rpmsg. It sends resource requests to RPM firmware, waits for acknowledgements, parses RPM response messages, and populates child devices under the RPM rpmsg endpoint.

## Important APIs/Data Structures
`struct qcom_smd_rpm` holds the rpmsg endpoint, device, acknowledgement completion, send mutex, and last acknowledgement status. Wire structures are `struct qcom_rpm_header`, `struct qcom_rpm_request`, and `struct qcom_rpm_message`. The exported API is `qcom_rpm_smd_write()`, which sends a request for a resource type/ID and state flags.

Constants encode the RPM request service (`"req\0"`), error message type (`"err\0"`), and message-ID response (`"msg#"`).

## Control Flow
`qcom_rpm_smd_write()` validates that the SMD packet is below 256 bytes, allocates a packet, serializes the send/ack pair with `rpm->lock`, fills header/request fields and payload, sends via `rpmsg_send()`, and waits up to five seconds for `rpm->ack`. The rpmsg callback validates the service type and payload size, walks stacked response messages, converts known error text into `-ENXIO` or `-EINVAL`, stores `ack_status`, and completes the waiter.

Probe allocates state, initializes the mutex/completion, stores the endpoint, and populates child devices from the endpoint's OF node. Remove depopulates children. The rpmsg driver is registered at arch init time.

## Dependencies
The driver depends on rpmsg, OF platform population, completions, mutexes, endian helpers, and `linux/soc/qcom/smd-rpm.h`. It is related to `rpm-proc.c` through SMD edge setup, but the direct communication is via the rpmsg endpoint.

## Integration Points
Child RPM regulator/clock/power drivers can call `qcom_rpm_smd_write()` to send legacy RPM votes. Device-tree compatibles include generic SMD RPM entries and many SoC-specific RPM compatibles. The rpmsg endpoint callback is the only acknowledgement path.

## Risks
The static `msg_id` is protected by the send mutex in this function but is global to all RPM instances. Only one request can be in flight per `struct qcom_smd_rpm`, simplifying acknowledgement matching but limiting concurrency. The callback does not compare the returned `"msg#"` value with the sent message ID; it treats any valid response as the current ack. Response parsing relies on firmware-provided lengths and alignment. Payloads at or above 256 bytes are rejected.

## Test/Build Signals
The driver registers through `arch_initcall(qcom_smd_rpm_init)` and `register_rpmsg_driver()`. Runtime signals are successful rpmsg endpoint probe, populated child devices, `qcom_rpm_smd_write()` returning zero, and specific errors for nonexistent resources. Build coverage requires rpmsg and QCOM SMD RPM headers. No direct tests are included.
