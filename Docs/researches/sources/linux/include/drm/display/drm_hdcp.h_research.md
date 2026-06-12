# Research: sources/linux/include/drm/display/drm_hdcp.h

## Purpose
This header defines shared HDCP 1.4 and HDCP 2.2 protocol constants, message layouts, register offsets, timeouts, sequence-number helpers, SRM metadata, and content-type values for DRM display drivers.

## Important APIs/data structures
- HDCP 1.4 constants cover check period, key/status lengths, DDC address/register offsets, repeater/device-count masks, and SHA-1 terminator.
- HDCP 2.2 constants define stream types, message IDs, nonce/key/signature lengths, receiver limits, capability masks, RXINFO parsing, timeouts, HDMI register offsets, and RXSTATUS masks.
- Packed HDCP 2.2 message structs include certificate, stream ID/type, TxCaps, AKE, LC, SKE, repeater receiver-list/ack/stream-manage/stream-ready messages.
- `drm_hdcp_be24_to_cpu()` and `drm_hdcp_cpu_to_be24()` convert 24-bit big-endian sequence numbers.
- SRM constants and `struct hdcp_srm_header` describe revocation-list headers.
- `DRM_MODE_HDCP_CONTENT_TYPE0` and `DRM_MODE_HDCP_CONTENT_TYPE1` map content-type policy.

## Control flow
The header supplies message formats for HDCP authentication state machines. A transmitter implementation sends AKE init/cert/KM messages, performs locality check, sends session key material, handles repeater receiver lists and stream management, polls RXSTATUS with the specified timeouts, and parses SRM revocation data using these layouts.

## Dependencies
It includes `<linux/types.h>` and uses fixed-width, endian, boolean, packed, and `BIT()` constructs. Transport-specific DP offsets live in `drm_dp.h`; this header defines shared and HDMI-specific protocol data.

## Integration points
HDCP authentication implementations for HDMI, DVI, and DisplayPort use these definitions. DRM connector content protection properties, revocation checking helpers, and MST stream encryption queries integrate with the protocol structures and content-type constants.

## Risks
Packed cryptographic protocol messages must match the spec exactly; padding or endian mistakes break authentication. Timeouts differ between HDMI and DP and must be applied correctly by transport code. `HDCP_2_2_MAX_CONTENT_STREAMS_CNT` is noted as hardware-specific but fixed here, so MST implementations must respect platform capacity. Sequence numbers are 24-bit and must not be treated as native 32-bit wire fields.

## Test/build signals
Build signals include HDCP helper/driver compilation and correct packed-struct sizes. Runtime signals include HDCP 1.4/2.2 authentication success, repeater topology validation, SRM revocation handling, correct content-type enforcement, timeout behavior matching transport, and no sequence-number endian failures.
