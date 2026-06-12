# Research: sources/linux/drivers/gpu/drm/xe/abi/gsc_proxy_commands_abi.h

## Purpose
This header defines the firmware ABI for GSC proxy messages used by the Xe driver to relay traffic among KMD, GSC, and CSME endpoints.

## Important APIs/data structures
`HECI_MEADDRESS_PROXY` identifies the proxy HECI client. `struct xe_gsc_proxy_header` contains a bit-packed `hdr`, source, destination, and status. Masks `GSC_PROXY_TYPE` and `GSC_PROXY_PAYLOAD_LENGTH` decode message type and payload length. Address constants identify KMD, GSC, and CSME. `enum xe_gsc_proxy_type` covers invalid, query, payload, end, and notification messages.

## Control flow
Proxy senders set the message type and payload length in `hdr`, choose source/destination addressing, append payload bytes, and inspect status on response/notification. A proxy exchange can query, stream payload messages, and end the transfer.

## Dependencies
The header includes `<linux/types.h>` and uses `GENMASK()` from kernel bitfield macros supplied by including contexts. The ABI is consumed by GSC proxy transport code.

## Integration points
Xe GSC proxy code uses these definitions to relay firmware/service messages that are not handled directly by the kernel driver endpoint.

## Risks
Incorrect length encoding can desynchronize proxy payload parsing. Source/destination constants must match firmware routing expectations. Packed layout and bit masks are ABI-sensitive.

## Test/build signals
Build signals are Xe GSC proxy users compiling. Runtime signals include proxy query/payload/end sequences, notifications, nonzero status handling, and payload length validation.
