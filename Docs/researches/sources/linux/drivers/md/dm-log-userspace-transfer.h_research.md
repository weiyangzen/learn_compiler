# Research: sources/linux/drivers/md/dm-log-userspace-transfer.h

## Purpose
This header declares the private transfer-layer interface used by the userspace dirty-log implementation. It also sets `DM_MSG_PREFIX` for consistent Device Mapper logging in the transfer/base userspace-log files.

## Important APIs/Data Structures
The header exposes three functions: `dm_ulog_tfr_init()` to allocate transfer resources and register the connector callback, `dm_ulog_tfr_exit()` to unregister and free them, and `dm_consult_userspace()` to send one request to the userspace daemon and optionally receive data. It does not define any structures itself; the request wire structures come from `linux/dm-log-userspace.h`.

## Control Flow
The intended lifecycle is initialization before dirty-log registration, repeated calls to `dm_consult_userspace()` from dirty-log callbacks, and transfer shutdown after dirty-log unregistration. `dm_consult_userspace()` is synchronous from the caller perspective even though replies arrive through the connector callback.

## Dependencies
The header depends on standard kernel integer and size types being available through includers. Its implementation depends on connector/netlink and Device Mapper logging, but those are intentionally hidden from users of this header.

## Integration Points
`dm-log-userspace-base.c` includes this header and treats the declared functions as its only transport abstraction. This keeps daemon communication separate from dirty-log policy, allowing the base file to focus on mirror region semantics.

## Risks
Because this is a private header, any signature change requires coordinated edits in both userspace-log source files. `DM_MSG_PREFIX` is defined here, so include ordering matters if another file also defines the prefix before including this header.

## Test/Build Signals
Successful build confirms the base and transfer source agree on function prototypes. Runtime validation is indirect: userspace dirty-log initialization should call `dm_ulog_tfr_init()`, and shutdown should call `dm_ulog_tfr_exit()` without leaked connector callbacks or transfer buffers.
