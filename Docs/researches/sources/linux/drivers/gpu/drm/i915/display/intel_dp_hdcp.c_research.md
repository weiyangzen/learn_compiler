# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_hdcp.c

## Purpose
This file adapts i915's generic HDCP authentication framework to DisplayPort and DP MST. It implements HDCP 1.x and HDCP 2.2 message transport over DP AUX/DPCD, link checks, capability probing, stream encryption controls, and shim registration.

## Important APIs and Data Structures
The exported API is `intel_dp_hdcp_init()`. Internally, `intel_dp_hdcp_shim` and `intel_dp_mst_hdcp_shim` provide the protocol callbacks used by `intel_hdcp_init()`. HDCP 1.x helpers read/write DP AUX HDCP registers for An, Aksv, Bksv, Bcaps, Binfo/Bstatus, Ri', KSV ready, KSV FIFO, and V' parts.

For HDCP 2.2, `struct hdcp2_dp_msg_data` maps message IDs to DP DPCD offsets, detectability, timeouts, and full-message read deadlines. `hdcp2_dp_msg_data[]` drives `intel_dp_hdcp2_write_msg()` and `intel_dp_hdcp2_read_msg()`. MST encryption helpers use `connector->hdcp.stream_transcoder`, `HDCP_STATUS`, `HDCP2_STREAM_STATUS`, and DDI HDCP select bits.

## Control Flow
Initialization checks platform HDCP support for the port. MST connectors get the MST shim, external SST DP connectors get the SST shim, and eDP is skipped. HDCP 1.x authentication writes An/Aksv, reads receiver capabilities and repeater topology, and polls link status bits for failures or reauth requests.

HDCP 2.2 reads receiver caps, writes messages in AUX-payload chunks without the generic message ID byte, waits for CP_IRQ or fixed delays depending on message type, reads message payloads in chunks, reconstructs the message ID for generic code, and special-cases receiver ID list sizing. Link checks translate DP RXSTATUS bits into generic HDCP reauth, integrity failure, or topology-change results.

MST stream encryption toggles `TRANS_DDI_HDCP_SELECT`, waits for per-transcoder stream encryption status, and verifies stream type on HDCP 2.2-capable generations. Remote MST capability probing uses the MST port AUX channel instead of the primary DP AUX.

## Dependencies
This file depends on DRM DP helper definitions for HDCP DPCD offsets, DRM HDCP helpers for message sizes and constants, i915 DDI register helpers, `intel_hdcp` core state, `intel_hdcp_shim`, DP/MST connector state, and wait queues/atomics used for CP_IRQ notification.

## Integration Points
The shim callbacks plug into generic i915 HDCP authentication and encryption orchestration. The DP AUX helpers are also coupled to low-level AUX transfer behavior for the special AKSV write, where hardware emits the secret key material. MST support integrates with stream-transcoder selection and MST remote AUX capability reads.

## Risks
HDCP timing is strict: missing CP_IRQ updates, incorrect timeout selection, or slow AUX reads can fail authentication. Message offsets omit generic HDCP 2.2 message IDs on the DP wire, so off-by-one buffer handling is a high-risk area. MST stream encryption depends on the correct connector being treated as the repeater/port-authentication participant. Capability probing retries for HDCP 2.2 because some monitors return unstable values; removing that tolerance would regress real sinks.

## Test and Build Signals
Build coverage should catch shim prototype or register macro drift. Runtime signals include HDCP 1.x and 2.2 authentication success on SST DP, MST HDCP enablement per stream, repeater topology reads, reauth handling, and KMS debug logs for AUX failures, timeout messages, or stream encryption status timeouts.
