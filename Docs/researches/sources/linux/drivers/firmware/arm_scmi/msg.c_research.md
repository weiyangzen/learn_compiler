# Research: sources/linux/drivers/firmware/arm_scmi/msg.c

## Purpose

`msg.c` provides SCMI transport message layout operations for transports that move an SCMI message as a contiguous service data unit. It converts between `struct scmi_xfer` buffers and the wire-format message header/payload layout required by the SCMI specification.

## Important APIs/Data Structures

- `struct scmi_msg_payld` is the transport SDU layout: a little-endian 32-bit SCMI header followed by little-endian payload words.
- `msg_command_size()` returns header plus command payload length.
- `msg_response_size()` returns header plus SCMI status word plus maximum response payload length.
- `msg_tx_prepare()` writes a packed SCMI header and copies TX payload into the transport buffer.
- `msg_read_header()` reads and endian-converts the SCMI header from a transport buffer.
- `msg_fetch_response()` extracts the SCMI status word into `xfer->hdr.status`, clamps `xfer->rx.len` to available data, and copies response payload.
- `msg_fetch_notification()` clamps and copies notification payload, which has no leading status word.
- `scmi_message_operations_get()` returns the static `scmi_message_operations` table consumed by the SCMI core transport setup.

## Control Flow

When a message-based transport is enabled, `driver.c` installs these operations into `scmi_trans_core_ops.msg`. On transmit, the transport asks for command size and calls `tx_prepare()` to encode the packed header and optional payload. On RX, the transport or core reads the header with `read_header()`, then response handling calls `fetch_response()` for command replies or `fetch_notification()` for notifications. The response path accounts for the SCMI status word; the notification path copies only the payload after the common header.

## Dependencies

The file depends on `linux/types.h` and local `common.h` for `struct scmi_xfer`, `struct scmi_message_operations`, and `pack_scmi_header()`. It uses endian helpers (`cpu_to_le32`, `le32_to_cpu`) and normal `memcpy`/`min_t` kernel helpers through included headers.

## Integration Points

- Integrated by `scmi_driver_init()` when `CONFIG_ARM_SCMI_HAVE_MSG` is enabled.
- Used by transport drivers implementing message-passing rather than shared-memory specific layouts.
- The core response and notification paths rely on the status/payload split implemented here to populate `struct scmi_xfer` before protocol code or notification dispatch consumes it.

## Risks

- Incorrect length accounting can underflow or copy stale payload data. The implementation clamps lengths when the received transport buffer is shorter than the expected prefix.
- Responses include a status word while notifications do not; mixing these paths would shift payload parsing by one word.
- The code assumes all SCMI header/status fields are little-endian as required by the specification.
- `xfer->rx.buf` must be preallocated and large enough for the clamped length by the core transfer pool.

## Test/Build Signals

- Build coverage requires `CONFIG_ARM_SCMI_HAVE_MSG` or any transport selecting the message-operations path.
- Runtime validation appears through successful command responses and notifications on message-based transports.
- Negative signals include protocol status corruption, shifted notification payloads, or transport RX lengths smaller than the header/status prefix; these should be observable as SCMI command errors or malformed event reports.
