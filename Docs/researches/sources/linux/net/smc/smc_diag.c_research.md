# Research: sources/linux/net/smc/smc_diag.c

## Purpose

`smc_diag.c` implements SOCK_DIAG support for AF_SMC sockets. It allows userspace diagnostic tools to dump SMC socket state, fallback information, connection cursor data, SMC-R link-group details, and SMC-D DMB details through the netlink socket diagnostic interface.

## Important APIs/data structures

- `struct smc_diag_dump_ctx` stores per-protocol dump positions for paginated netlink dumps.
- `smc_diag_msg_common_fill()` fills common socket identity fields from the CLC TCP socket.
- `smc_diag_msg_attrs_fill()` adds shutdown, UID, and inode metadata.
- `__smc_diag_dump()` builds one `struct smc_diag_msg` plus optional attributes based on requested diagnostic extensions.
- `smc_diag_dump_proto()` iterates the SMC v4 or v6 socket hash.
- `smc_diag_handler_dump()` starts the netlink dump for `SOCK_DIAG_BY_FAMILY`.
- `smc_diag_handler` registers AF_SMC with `sock_diag_register()`.

## Control flow

Userspace sends a SOCK_DIAG dump request for AF_SMC. `smc_diag_handler_dump()` verifies it is a family dump request and starts a netlink dump. `smc_diag_dump()` dumps `smc_proto` first and `smc_proto6` second when IPv6 is enabled. For each socket, `__smc_diag_dump()` fills the message header, determines the diagnostic mode as fallback TCP, SMC-D, or SMC-R, adds generic attributes, always adds fallback reason data, and conditionally adds connection, SMC-R link-group, or SMC-D DMB information based on requested extension bits.

## Dependencies

The file uses Linux sock_diag, inet_diag, netlink, and `linux/smc_diag.h` UAPI structures. It depends on `smc.h` for socket types and protocol globals, `smc_core.h` for connection/link-group helpers and GID formatting, and `smc_ism.h` for SMC-D GID conversion.

## Integration points

- Reads socket hash tables exposed by `smc_proto` and `smc_proto6`.
- Interprets `struct smc_sock`, `struct smc_connection`, and `struct smc_link_group` state produced by core connection setup.
- Reports SMC-D DMB identifiers and GIDs from `smcd_dev` state.
- Registers as a module-level SOCK_DIAG handler and exposes module aliases for AF_SMC diagnostics.

## Risks

- Diagnostic dumps walk socket hash lists under read lock, but per-connection/link-group state can change concurrently; checks such as `smc_conn_lgr_valid()`, `list_empty()`, and descriptor presence reduce but do not eliminate stale-read risk.
- Extension handling assumes requested structures fit in the skb; any `nla_put()` failure cancels the current message with `-EMSGSIZE`.
- IPv6 address fields are conditional on `CONFIG_IPV6`, so build coverage must include both configurations.
- SMC-D DMB info requires `conn->rmb_desc`; missing descriptors suppress that extension.

## Test/build signals

- Build as a module with SOCK_DIAG and AF_SMC definitions available.
- Diagnostic dumps should return both IPv4 and IPv6 sockets where configured, preserve pagination positions, and not fail on sockets using TCP fallback.
- Extension tests should request connection info, SMC-R link-group info, and SMC-D DMB info separately and together.
- Race-oriented tests should dump while connections close, fall back, or link groups terminate.
