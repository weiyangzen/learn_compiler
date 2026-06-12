# Research: sources/linux/include/uapi/linux/xfrm.h

## Purpose
Defines the user-space ABI for Linux XFRM/IPsec state and policy management over netlink.

## Important APIs/data structures
Exports address/id/selector/lifetime/replay/algorithm/security-context structures, policy and SA direction/mode/share constants, `XFRM_MSG_*` netlink message types, attribute enums, state/policy info structs, mark and stats structs, acquire/expire/migrate/mapping/default messages, and offload/interface metadata.

## Control flow
User space sends XFRM netlink messages to create, update, query, delete, flush, migrate, and monitor security associations and policies. Attributes carry algorithms, templates, replay windows, marks, security contexts, encapsulation, and offload data.

## Dependencies
Includes `linux/in6.h`, `linux/types.h`, and `linux/stddef.h`.

## Integration points
Used by IPsec keying daemons, `ip xfrm`, kernel XFRM state/policy databases, LSM labeling, netlink monitoring, and hardware offload paths.

## Risks
The header explicitly warns that structure sizes must not change because they cross the netlink ABI. Flexible arrays, counted security contexts, replay ESN bitmaps, and attribute numbering are high-risk compatibility areas.

## Test/build signals
Signals include `ip xfrm` state/policy add/delete/list tests, algorithm attribute parsing, replay/ESN tests, acquire/expire events, migration/default policy messages, and 32/64-bit netlink ABI checks.
