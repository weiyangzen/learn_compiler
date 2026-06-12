# Research: sources/linux/include/uapi/linux/dm-log-userspace.h

## Purpose
This header defines the userspace protocol used by the device-mapper userspace dirty-log module. It lets a kernel device-mapper mirror log implementation forward dirty-log operations to a userspace daemon over netlink connector messages.

## Important APIs/data structures
The request type constants `DM_ULOG_CTR` through `DM_ULOG_IS_REMOTE_RECOVERING` map to dirty-log operations such as construct, destruct, suspend hooks, resume, region clean/sync queries, flush, mark or clear region, resync work, sync count, and status generation. `DM_ULOG_REQUEST_MASK` and `DM_ULOG_REQUEST_TYPE()` isolate the low 8-bit request code from the reserved upper bits.

`struct dm_ulog_request` is the wire envelope. It carries a local unique ID, a `DM_UUID_LEN` UUID, ABI `version`, signed `error`, sequence number, request type, payload size, and a flexible `data[]` payload. `DM_ULOG_REQUEST_VERSION` is currently `3`, with version history documenting constructor device-name returns and integrated flush payloads.

## Control flow
A userspace log daemon binds a `NETLINK_CONNECTOR` socket to `CN_IDX_DM`, joins the group, receives a `dm_ulog_request` plus optional payload, processes it according to `request_type`, sets `error` and `data_size`, optionally fills response payload, and returns the same envelope to the kernel. Most operations are request-response translations of dirty-log callbacks. `DM_ULOG_FLUSH` can also batch region marks when the constructor enabled `integrated_flush`.

## Dependencies
The header includes `linux/types.h` and `linux/dm-ioctl.h` for `DM_UUID_LEN`. Comments refer to the kernel dirty-log API in `dm-dirty-log.h` and to connector netlink group constants, but those definitions are not included here.

## Integration points
The ABI is used by cluster-aware or userspace-managed mirror log implementations. It integrates with device-mapper UUID identity, netlink connector delivery, and target table constructor arguments. String status payloads integrate with device-mapper `STATUSTYPE_INFO` and `STATUSTYPE_TABLE` style reporting.

## Risks
Payload shape depends entirely on the request type, so mismatching `data_size` and type semantics can corrupt interpretation of region IDs, status strings, or result structures. The UUID plus LUID pairing is important when active and inactive tables share a UUID. Userspace should mask request types for forward compatibility and should tolerate unknown reserved bits.

## Test/build signals
Build coverage should confirm the header includes cleanly after `dm-ioctl.h`. Protocol tests can synthesize each `DM_ULOG_*` request, verify expected payload lengths, confirm `DM_ULOG_REQUEST_TYPE()` masks high bits, and check that version 3 daemons handle both plain and integrated flush requests.
