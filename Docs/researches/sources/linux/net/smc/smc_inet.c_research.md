# Research: sources/linux/net/smc/smc_inet.c

## Purpose

`smc_inet.c` registers IPPROTO_SMC as an INET and optional INET6 stream protocol. It connects the SMC socket implementation to Linux socket creation, protocol hashing, and `proto_ops` dispatch for IPv4 and IPv6.

## Important APIs/data structures

- `smc_inet_prot` defines the IPv4 SMC `struct proto`, including object size, hash/unhash callbacks, release callback, and socket initialization.
- `smc_inet_stream_ops` maps stream socket operations to SMC implementations such as `smc_bind()`, `smc_connect()`, `smc_accept()`, `smc_sendmsg()`, and `smc_recvmsg()`.
- `smc_inet_protosw` registers `SOCK_STREAM` plus `IPPROTO_SMC` with the INET protocol switch.
- Under `CONFIG_IPV6`, `struct smc6_sock`, `smc_inet6_prot`, `smc_inet6_stream_ops`, and `smc_inet6_protosw` provide the IPv6 equivalent.
- Public lifecycle functions are `smc_inet_init()` and `smc_inet_exit()`.

## Control flow

During initialization, `smc_inet_init()` registers the IPv4 proto and then registers the INET protocol switch. If IPv6 is enabled, it registers the IPv6 proto and IPv6 protocol switch, with rollback if either IPv6 registration step fails. Socket initialization runs through `smc_inet_init_sock()`, which initializes common SMC socket state with `smc_sk_init()` and creates the internal CLC TCP socket with `smc_create_clcsk()`.

Exit unregisters IPv6 protocol switch/proto first when present, then unregisters IPv4 protocol switch/proto.

## Dependencies

The file depends on `<net/protocol.h>`, `<net/sock.h>`, `smc_inet.h`, and `smc.h`. The actual socket operations and hash tables are declared outside this file in the broader SMC socket implementation.

## Integration points

- Called by module initialization and exit code to expose or remove IPPROTO_SMC.
- Dispatches all user socket operations to the SMC socket layer.
- Creates the CLC socket needed for TCP-based negotiation and fallback.
- Provides the protocol objects that `smc_diag.c` later walks for diagnostics.

## Risks

- IPv6 registration rollback must keep IPv4 state consistent if IPv6 setup fails.
- `smc_inet_init_sock()` can fail when creating the CLC socket; socket creation callers must handle the returned error.
- IPv6 object size includes `struct ipv6_pinfo`, and the `ipv6_pinfo_offset` must remain correct if `struct smc6_sock` changes.

## Test/build signals

- Build with and without `CONFIG_IPV6`.
- Runtime smoke tests should create AF_INET/SOCK_STREAM/IPPROTO_SMC sockets and, when configured, AF_INET6 equivalents.
- Failure injection around IPv6 registration or CLC socket creation should leave no stale registered protocol switches.
