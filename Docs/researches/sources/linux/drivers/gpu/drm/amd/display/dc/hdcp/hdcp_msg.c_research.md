# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hdcp/hdcp_msg.c

## Purpose
Implements HDCP protection message transport over HDMI/DVI I2C and DisplayPort DPCD/AUX. It maps HDCP message IDs to read/write direction, offsets, or DPCD addresses, selects a transport by signal and HDCP version, and retries failed transactions.

## Important APIs and Data Structures
- `dc_process_hdcp_msg()` is the exported entry point.
- `hdcp_cmd_is_read[]` maps `enum hdcp_message_id` to read/write direction.
- `hdcp_i2c_offsets[]` maps HDCP messages to HDMI/DVI I2C offsets.
- `hdcp_dpcd_addrs[]` maps messages to DP DPCD addresses.
- `struct protection_properties` pairs support status with a `process_transaction()` callback.
- `hdmi_14_process_transaction()` submits I2C payloads through `dm_helpers_submit_i2c()`.
- `dp_11_process_transaction()` uses `dpcd_access_helper()` to read/write DPCD.

## Control Flow
`dc_process_hdcp_msg()` validates the message pointer and ID, selects protection properties using signal type and version, rejects unsupported transports, attempts the transaction once, then retries up to `max_retries`. HDMI writes allocate a one-byte-offset-prefixed buffer; HDMI reads use an offset payload followed by a read payload. DP access chunks transfers to `DEFAULT_AUX_MAX_DATA_SIZE`, with special repeated handling for HDCP 1.4 KSV FIFO reads.

## Dependencies
The file depends on display services, helper I2C submission, HDCP message types, signal types, core link types, link services, link hardware sequencing, and DPCD helpers. It uses `core_link_read_dpcd()` and `core_link_write_dpcd()` for DP/AUX access.

## Integration Points
The HDCP authentication state machine uses this transport layer to move protocol messages. Link configuration supplies the `dc_link`, DDC context, signal type, DPCD dongle caps, and retry count. DP VGA converters are explicitly treated as unsupported for HDCP 1.4 DP.

## Risks
HDCP 2.2 currently reuses HDMI 1.4 and DP 1.1 transport property names with TODO comments, so protocol-specific transport differences may be hidden. KSV FIFO logging uses error-level logs for informational messages. Invalid or sentinel DPCD/I2C offset entries rely on message validation and transport selection rather than per-message support checks. Buffer allocation is per HDMI write transaction.

## Test and Build Signals
Build requires HDCP message enums to align with array initializers. Runtime signals include successful HDCP 1.4 and 2.2 authentication over HDMI, DP, MST, and eDP, bounded AUX chunking for large messages, correct retry behavior, and clean unsupported status on invalid IDs or unsupported signal/dongle combinations.
