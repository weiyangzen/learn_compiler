# Research: sources/linux/net/netfilter/nf_conntrack_proto_generic.c

## Purpose
This file defines the generic L4 conntrack protocol fallback used when no protocol-specific tracker exists. It supplies a default timeout and optional timeout-policy netlink serialization.

## Important APIs/Data Structures
- `nf_ct_generic_timeout` is the default generic timeout of `600 * HZ`.
- `nf_conntrack_generic_init_net()` initializes `nf_generic_pernet(net)->timeout`.
- `nf_conntrack_l4proto_generic` is the fallback `struct nf_conntrack_l4proto`, using protocol number `255` and allowing tuple clashes.
- Under `CONFIG_NF_CONNTRACK_TIMEOUT`, `generic_timeout_nlattr_to_obj()` and `generic_timeout_obj_to_nlattr()` convert timeout policy attributes.

## Control Flow
Per-net initialization writes the default timeout. Timeout-policy parsing either updates the passed timeout object or the per-net generic timeout. If no netlink timeout attribute is present, it copies the current per-net default into the object. Serialization writes the timeout in seconds.

## Dependencies
The file depends on jiffies/timer definitions, conntrack L4 protocol structures, per-net generic conntrack storage, and optional nfnetlink cttimeout headers.

## Integration Points
`nf_ct_l4proto_find()` in `nf_conntrack_proto.c` returns this object for unrecognized L4 protocols. The standalone sysctl layer exposes the per-net generic timeout.

## Risks
Generic tracking has no packet parser, state machine, checksum validation, or tuple fields beyond the core tuple, so it is intentionally less precise than protocol-specific trackers. Allowing clashes is necessary but can reduce discrimination between ambiguous flows.

## Test/Build Signals
Build coverage is minimal unless `CONFIG_NF_CONNTRACK_TIMEOUT` is enabled. Runtime checks should confirm fallback selection for unknown protocols, sysctl/default timeout initialization, and cttimeout netlink round-tripping.
