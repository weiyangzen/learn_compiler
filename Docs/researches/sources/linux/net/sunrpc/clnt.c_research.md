# Research: sources/linux/net/sunrpc/clnt.c

## Purpose
This file implements the high-level SunRPC client interface and the core finite-state machine for issuing RPC calls. It covers client creation, registration, pipefs/debugfs/sysfs integration, transport selection and switching, task lifecycle, request encoding/transmission/retry/decoding, NULL pings, backchannel reply tasks, and multi-transport trunking helpers.

## Important APIs/Data Structures
- Public client APIs include `rpc_create()`, `rpc_clone_client()`, `rpc_clone_client_set_auth()`, `rpc_switch_client_transport()`, `rpc_shutdown_client()`, `rpc_release_client()`, `rpc_bind_new_program()`, `rpc_run_task()`, `rpc_call_sync()`, and `rpc_call_async()`.
- Transport helpers include `rpc_clnt_iterate_for_each_xprt()`, `rpc_clnt_add_xprt()`, `rpc_clnt_test_and_add_xprt()`, `rpc_clnt_probe_trunked_xprts()`, `rpc_clnt_manage_trunked_xprts()`, and xprt switch add/remove/lookup helpers.
- Address/capacity APIs include `rpc_peeraddr()`, `rpc_peeraddr2str()`, `rpc_localaddr()`, `rpc_max_payload()`, `rpc_max_bc_payload()`, and `rpc_num_bc_slots()`.
- The call FSM is split across `call_start`, `call_reserve`, `call_refresh`, `call_allocate`, `call_encode`, `call_bind`, `call_connect`, `call_transmit`, `call_status`, and `call_decode`.
- `struct rpc_clnt`, `struct rpc_task`, `struct rpc_rqst`, `struct rpc_xprt`, and `struct rpc_xprt_switch` are the main data structures manipulated here.

## Control Flow
- `rpc_create()` builds or reuses a transport, configures reserved/reuse port behavior, creates an xprt switch, constructs a client, optionally pings, and may add extra `nconnect` transports.
- `rpc_new_client()` initializes client identity, program/version tables, credentials, timeout defaults, RTT metrics, pipefs state, sysfs/debugfs entries, auth handle, and per-net client list membership.
- `rpc_run_task()` allocates a task, attaches the client and message, starts at `call_start`, and executes the scheduler.
- The FSM reserves a transport slot, refreshes credentials, allocates buffers, encodes the RPC header and auth-wrapped arguments, binds a port, connects, transmits, waits for a reply, handles status/retry rules, and decodes the reply header plus auth verifier.
- Retry paths distinguish allocation pressure, stale credentials, garbage replies, rpcbind failures, connection errors, soft/softconn timeouts, hard retries, and no-retrans-timeout semantics.
- Client shutdown marks the client closed, signals all tasks, waits for active tasks to drain, then releases auth, transport, debugfs/sysfs/pipefs state, metrics, IDs, and rpciod references.
- Transport management can switch the primary transport, add tested extra transports, offline or reprobe trunked transports, and adjust connect timeouts across all transports.

## Dependencies
- Depends on SunRPC scheduler, auth, transport, xprt switch, rpcbind, pipefs, metrics, sysfs, debugfs, and tracepoint infrastructure.
- Uses Linux networking socket helpers to derive local addresses.
- Integrates with per-net SunRPC state from `netns.h`.
- Backchannel task support is compiled under `CONFIG_SUNRPC_BACKCHANNEL`; swap hooks are under `CONFIG_SUNRPC_SWAP`.

## Integration Points
- Higher-level protocols such as NFS construct clients through `rpc_create()` and issue calls through `rpc_call_sync()` or `rpc_call_async()`.
- Auth modules plug into the FSM through `rpcauth_create`, `rpcauth_refreshcred`, `rpcauth_marshcred`, `rpcauth_wrap_req`, `rpcauth_checkverf`, and `rpcauth_unwrap_resp`.
- Transport implementations provide buffer allocation, bind, connect, transmit, backchannel, and timeout behavior.
- Pipefs mount/umount notifier callbacks create or remove per-client pipe directories for programs with `pipe_dir_name`.
- Debugfs and sysfs registration expose client/transport observability.

## Risks
- The FSM has many retry loops; incorrect status mapping can cause silent hangs, excessive retransmits, or premature failure.
- Client lifetime spans references from tasks, parent clones, auth release, delayed free work, pipefs, debugfs, xprt switches, and rpciod; ordering is delicate.
- `rpc_switch_client_transport()` unregisters and reregisters observability/auth state and must correctly revert on failure.
- Transport selection for moveable tasks and removal of offline transports depends on queue length accounting and RCU-protected xprt switch state.
- Reply decode handles stale credentials and out-of-sequence GSS replies specially; regressions can break RPCSEC_GSS recovery.
- Some address helper comments and constants use "loopback" naming for ANY addresses, so callers must verify semantics rather than names.

## Test/Build Signals
- Build coverage should include core SunRPC, backchannel, debug, swap, and multiple transport classes.
- Runtime tests should cover successful sync/async calls, NULL ping, rpcbind/autobind, soft and hard timeout behavior, stale credentials, malformed replies, disconnect/reconnect, nconnect, transport add/remove, and shutdown with active tasks.
- Tracepoints such as `rpc_request`, `rpc_call_status`, `rpc_timeout_status`, `rpc_clnt_new`, and `rpc_clnt_replace_xprt` are key signals.
- Integration tests through NFS mount, reconnect, and failover scenarios provide broad practical coverage.
