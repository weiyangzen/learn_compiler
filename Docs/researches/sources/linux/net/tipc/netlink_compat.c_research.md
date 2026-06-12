# Research: sources/linux/net/tipc/netlink_compat.c

## Purpose
`netlink_compat.c` implements the legacy `tipc-config` TLV generic netlink interface by translating old TLV requests into modern TIPC generic netlink v2 operations and translating v2 replies back into TLV/string formats.

## Important APIs/data structures
- `ULTRA_STRING_MAX_LEN`, `TIPC_SKB_MAX`, and `REPLY_TRUNCATED` preserve legacy reply-size behavior.
- `struct tipc_nl_compat_msg` carries legacy command metadata, request TLV, reply skb, net namespace, and destination socket.
- `struct tipc_nl_compat_cmd_dump` describes dump commands with optional header, v2 dump callback, and reply formatter.
- `struct tipc_nl_compat_cmd_doit` describes state-changing commands with v2 doit callback and TLV-to-netlink transcoder.
- TLV helpers include `tipc_skb_tailroom()`, `TLV_GET_DATA_LEN()`, `tipc_add_tlv()`, `tipc_tlv_init()`, `tipc_tlv_sprintf()`, `tipc_tlv_alloc()`, and `tipc_get_err_tlv()`.
- Core adapters `tipc_nl_compat_dumpit()` and `tipc_nl_compat_doit()` run v2 dump/doit handlers behind the legacy API.
- Format/transcode helpers cover bearer, link stats, link lists, media, name table, publications, sockets, nodes, net ID/address, and stats.
- `tipc_nl_compat_handle()` maps legacy `TIPC_CMD_*` commands to adapter descriptors.
- `tipc_nl_compat_recv()` validates permissions/TLVs, dispatches, maps errors to legacy error TLVs, and unicasts the reply.
- `tipc_netlink_compat_start()`/`stop()` register the legacy family.

## Control flow
Receive starts at the legacy family `doit` handler. The code extracts the old command from `tipc_genlmsghdr`, verifies admin capability for privileged commands, validates the TLV request if present, and dispatches by command ID. Dump commands allocate a legacy reply skb, create a synthetic v2 netlink request, call the v2 dump callback repeatedly, parse each generated v2 message, and append legacy TLV or text output through a formatter. Doit commands allocate a synthetic v2 attribute buffer, transcode TLV payload into nested attributes, parse them into `genl_info`, and call the selected v2 setter under RTNL.

Reply flow maps unsupported/permission/invalid-TLV errors to legacy error strings. If a reply exists, the code prepends the original netlink/genl headers, updates `nlmsg_len`, and sends it with `genlmsg_unicast()`.

## Dependencies
- TIPC v2 handlers and policies from `bearer.h`, `link.h`, `name_table.h`, `socket.h`, `node.h`, `net.h`, and `netlink.c`.
- Legacy UAPI structures and TLV macros from `<linux/tipc_config.h>`.
- Generic netlink dump/doit infrastructure, `genl_dumpit_info`, `netlink_callback`, and RTNL locking.
- String validation helpers such as `string_is_terminated()`.

## Integration points
- Provides backward compatibility for old users while reusing modern v2 subsystem handlers.
- Name-table, socket, node, link, bearer, media, and net modules expose their data/actions through compatibility formatters.
- `netlink.h` declares its start/stop functions for module lifecycle sequencing.

## Risks
- Transcoding must preserve legacy byte order. Legacy TLV payloads often store big-endian fields while v2 attributes are host-order values.
- Many formatter paths assume required nested v2 attributes exist; malformed or partial v2 replies can produce `-EINVAL`.
- Reply truncation intentionally hides `-EMSGSIZE` in some cases to match legacy semantics; users may receive truncated text rather than an error.
- `tipc_nl_compat_doit()` holds RTNL while calling transcoders and v2 handlers. Handlers must not acquire locks in conflicting order.
- `perc()` divides by the supplied total; link-stat formatters rely on nonzero profiling counters.
- The compatibility family uses relaxed generic netlink validation and manual TLV checks, so every command-specific length/string check matters.

## Test/build signals
- Legacy command tests should cover bearer enable/disable/list, link stats/list/set/reset, name-table show, ports show, media list, node list, net ID get/set, node address set, and stats.
- Tests should include malformed TLVs, unterminated names, short payloads, unsupported commands, non-admin privileged commands, and reply truncation near `ULTRA_STRING_MAX_LEN`.
- Build coverage depends on all v2 handler prototypes staying compatible with the adapter tables.
