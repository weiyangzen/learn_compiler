# Research: sources/linux/include/linux/sunrpc/bc_xprt.h

## Purpose
Declares SUNRPC backchannel request management used for callback traffic over an existing client transport.

## Important APIs/data structures
When `CONFIG_SUNRPC_BACKCHANNEL` is enabled, APIs include `xprt_lookup_bc_request()`, `xprt_complete_bc_request()`, `xprt_init_bc_request()`, `xprt_setup_backchannel()`, `xprt_destroy_backchannel()`, socket backchannel helpers, `svc_is_backchannel()`, and `set_bc_enabled()`. Disabled builds provide no-op fallbacks.

## Control flow
A transport preallocates backchannel requests, enqueues incoming callbacks to an RPC service, completes them by XID, and tears down preallocations when the transport or service is destroyed. Fallback code compiles out the behavior.

## Dependencies
Depends on service sockets, RPC transports, RPC tasks, request slots, and the `CONFIG_SUNRPC_BACKCHANNEL` option.

## Integration points
Used mainly by NFSv4.1 callback channels and transports that share a connection for client-to-server and server-to-client RPCs.

## Risks
Preallocated request lifetime and shared transport teardown must be ordered carefully. Disabled-config fallbacks should not leave callers assuming callbacks are available.

## Test/build signals
NFSv4.1 callback tests, backchannel slot accounting, transport teardown tests, and builds with backchannel enabled and disabled are key signals.
