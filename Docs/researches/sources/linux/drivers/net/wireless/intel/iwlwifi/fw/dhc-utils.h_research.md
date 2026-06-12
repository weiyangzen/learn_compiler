# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/dhc-utils.h

## Purpose
`dhc-utils.h` provides inline helpers for decoding DEBUG_HOST_COMMAND response packets across notification ABI versions. It hides whether the firmware uses the v1 or newer DHC response structure.

## Important APIs/data structures
- `iwl_dhc_resp_status()` returns the DHC status field or `(u32)-1` when the packet payload is too short.
- `iwl_dhc_resp_data()` returns a pointer to response data and stores its length, or returns `ERR_PTR(-EINVAL)` for short packets.
- It switches between `struct iwl_dhc_cmd_resp` and `struct iwl_dhc_cmd_resp_v1`.

## Control flow
Both helpers call `iwl_fw_lookup_notif_ver(fw, IWL_ALWAYS_LONG_GROUP, DEBUG_HOST_COMMAND, 1)`. Notification version 2 or newer uses the current response layout; older firmware uses v1. Each branch validates `iwl_rx_packet_payload_len(pkt)` against the selected header size before reading fields or returning the trailing data pointer.

## Dependencies
- Depends on firmware image/version lookup from `fw/img.h`.
- Uses DHC command structures from `api/dhc.h`, command IDs from `api/commands.h`, and RX packet helpers.
- Uses Linux `ERR_PTR()` conventions.

## Integration points
- Shared utility for callers that send or parse DEBUG_HOST_COMMAND responses without duplicating version checks.
- Indirectly depends on `img.c` command/notification version lookup correctness.

## Risks
- Callers must check `ERR_PTR()` from `iwl_dhc_resp_data()` and not treat it as data.
- `(u32)-1` is an error sentinel for status; callers must not confuse it with a valid firmware status.
- The helpers assume `pkt` is non-null as documented.

## Test/build signals
- Compile consumers against both DHC response structure definitions.
- Unit-style packet tests should cover notification version 1, version 2, exact minimum lengths, and short payloads.
