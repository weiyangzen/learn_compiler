# Research: sources/linux/include/uapi/linux/tipc_netlink.h

## Purpose
This header defines the generic netlink ABI for TIPC version 2 management. It names the family as `TIPCv2`, fixes the exported version, and assigns command and attribute identifiers for configuring bearers, media, links, nodes, socket state, publications, monitor peers, network identity, and security keys.

## Important APIs/Data Structures
The core API is a set of enum values: `TIPC_NL_*` commands, top-level `TIPC_NLA_*` attributes, and nested namespaces such as `TIPC_NLA_BEARER_*`, `TIPC_NLA_LINK_*`, `TIPC_NLA_STATS_*`, `TIPC_NLA_SOCK_*`, and `TIPC_NLA_PROP_*`. The file does not define structs; its ABI is the numeric layout of netlink command and attribute IDs.

## Control Flow
Userspace sends a generic netlink message with one `TIPC_NL_*` command, then supplies the corresponding nested `TIPC_NLA_*` attributes. Kernel replies use the same namespaces for dumps and acknowledgements.

## Dependencies
It is self-contained apart from netlink conventions supplied by users of the header.

## Integration Points
TIPC administration tools, socket diagnostics, and kernel TIPC generic netlink handlers must agree on these IDs.

## Risks
Numeric enum order is ABI. New values must append before max sentinels, and nested attributes must match the command handler's policy.

## Test/Build Signals
Build coverage comes from UAPI header export and userspace compilation. Runtime signals include successful generic netlink family lookup, accepted TIPC commands, and correctly parsed nested attributes in dumps.
