# Research: sources/linux/fs/nfs/callback.c

## Purpose
`callback.c` owns the NFSv4 callback service lifecycle and callback authentication policy. It creates the SUNRPC service, binds callback transports per network namespace, starts service threads, handles backchannel setup for NFSv4.1+, and verifies GSS principals for callback requests.

## Important APIs/Data Structures
- `nfs_callback_up()` and `nfs_callback_down()` are the public lifecycle entry points for a minor-version callback service.
- `struct nfs_callback_data` tracks global service users and the `svc_serv` per minor version in `nfs_callback_info`.
- `nfs_callback_up_net()` and `nfs_callback_down_net()` manage per-net namespace users and callback xprts.
- `nfs_callback_start_svc()` sets the requested callback thread count and attaches the service to the RPC backchannel transport when needed.
- `check_gss_callback_principal()` verifies RPCSEC_GSS callback principals for NFSv4.0.
- `nfs4_callback_program` registers callback RPC program metadata, versions, and authentication hooks.

## Control Flow
1. `nfs_callback_up()` serializes lifecycle changes with `nfs_callback_mutex`, creates the service if absent, brings up per-net callback state, starts threads, and increments global users.
2. For NFSv4.0, per-net setup binds IPv4 and IPv6 TCP listener sockets. For minor versions greater than zero, it enables backchannel service when the transport supports `bc_setup`.
3. The callback service thread runs `svc_recv()` until `svc_thread_should_stop()` requests shutdown.
4. `nfs_callback_down()` decrements per-net and global users, destroys per-net xprts when the last net user exits, and destroys/nullifies the backchannel service when the last global user exits.
5. Callback RPC authentication first filters auth flavor, then compound processing performs client and principal checks.

## Dependencies
- SUNRPC service, transport, socket, and backchannel APIs.
- NFS network namespace state such as `cb_users`, `nfs_callback_tcpport`, and `nfs_callback_tcpport6`.
- Callback XDR service versions `nfs4_callback_version1` and `nfs4_callback_version4` defined in `callback_xdr.c`.
- NFS client structures for minor version, hostname, acceptor, and RPC client peer data.
- Kernel freezer support for callback service threads.

## Integration Points
- NFSv4 client setup calls `nfs_callback_up()` when callback capability is needed and `nfs_callback_down()` during teardown.
- NFSv4.1+ sessions use the saved `xprt->bc_serv` when initializing the backchannel.
- The callback XDR dispatcher uses `nfs4_callback_program` to route CB_NULL and CB_COMPOUND procedures.
- Principal checking is called from `nfs4_callback_compound()` for v4.0 callback authentication.

## Risks
- Lifecycle accounting is split between global users and per-net users; underflow or unbalanced up/down calls would destroy shared callback service too early or leak it.
- IPv6 listener failure is tolerated only for `-EAFNOSUPPORT`; other failures abort service setup.
- RPC_AUTH_GSS is denied on backchannel callbacks, so any future GSS backchannel support would require coordinated changes here and in XDR processing.
- `nfs_callback_down()` assumes a valid service for the minor version; callers must not down a service that was never brought up.

## Test/Build Signals
- Build with NFSv4 enabled and callback XDR versions linked.
- Runtime tests should cover v4.0 listener creation, v4.1 backchannel enablement, repeated up/down reference counts, IPv6 unsupported environments, and GSS principal accept/reject cases.
- Logs include callback listener port messages and service start/destroy debug output.
