# Research: sources/linux/net/sunrpc/auth_gss/auth_gss.c

## Purpose
`auth_gss.c` implements RPCSEC_GSS client authentication as a SunRPC `RPC_AUTH_GSS` provider. It creates and caches GSS auth handles, obtains security contexts from user space through rpc_pipefs upcalls, stores per-credential contexts, and implements credential marshalling, verifier validation, integrity/privacy wrapping, response unwrapping, refresh, and sequence-window reencode decisions.

## Important APIs and Data Structures
- `struct gss_auth` embeds `struct rpc_auth` and holds the GSS mechanism, service level, client, net namespace, target name, and two pipefs upcall pipes.
- `struct gss_pipe` wraps an `rpc_pipe`, pipe directory object, client pointer, name, and kref.
- `struct gss_upcall_msg` represents an in-flight upcall/downcall pair, including UID, service name, pipe message, wait queues, and a resulting `gss_cl_ctx`.
- `gss_create()`, `gss_destroy()`, `gss_lookup_cred()`, and `gss_create_cred()` back `authgss_ops`.
- `gss_marshal()`, `gss_validate()`, `gss_wrap_req()`, `gss_unwrap_resp()`, `gss_refresh()`, `gss_key_timeout()`, and `gss_xmit_need_reencode()` back `gss_credops`.
- Pipe operations `gss_v0_upcall()`, `gss_v1_upcall()`, `gss_pipe_downcall()`, open/release, and destroy callbacks implement the user-space context exchange.

## Control Flow
Auth creation canonicalizes cloned clients to a shared parent, looks for an existing hashed `gss_auth`, then allocates a new one if needed. New auth objects resolve a mechanism by pseudoflavor, derive the service level, initialize the generic credential cache, and create both modern `gssd` and legacy mechanism-named pipes. New credentials start as `RPCAUTH_CRED_NEW`, forcing `gss_cred_init()` or `gss_refresh()` to create an upcall. User space opens one pipe version per net namespace, reads a v0 or v1 request, and writes a downcall containing context lifetime, window, wire context, imported security context, and optional acceptor name. The resulting context is installed with RCU and the credential becomes up to date.

On transmit, `gss_marshal()` writes the RPCSEC_GSS credential, assigns a sequence number, and computes a verifier MIC over the call header. `gss_wrap_req()` then either leaves the request unwrapped, adds integrity checksum framing, or encrypts for privacy. On receive, `gss_validate()` checks the reply verifier against cached sequence numbers, and `gss_unwrap_resp()` validates integrity/privacy framing before delegating to the upper-level XDR decoder.

## Dependencies
This file depends on generic auth helpers from `auth.c`, rpc_pipefs, XDR buffer/stream helpers, `gss_api` mechanism calls, `svcauth_gss` service initialization, net namespace state in `netns.h`, Linux RCU/refcount/wait queue primitives, and `trace/events/rpcgss.h`.

## Integration Points
It registers `authgss_ops` via `rpcauth_register()` with alias `rpc-auth-6`. It uses `gss_mech_get_by_pseudoflavor()`, `gss_pseudoflavor_to_service()`, and `gss_pseudoflavor_to_datatouch()` from the mechanism switch. It delegates MIC/wrap/unwrap to the selected mechanism, usually Kerberos from `gss_krb5_mech.c`. User-space integration is via rpc_pipefs and the `gssd` daemon. Server-side per-net setup calls `gss_svc_init_net()` and shutdown hooks.

## Risks
Upcall lifetime management is complex: pipe version selection, in-flight message deduplication, wait queues, and krefs must stay balanced across normal, timeout, signal, and pipe-close paths. Context pointers are RCU-protected and must not be freed before all readers finish. Sequence number handling interacts with request retransmission and reencoding windows; off-by-one or stale-window bugs can cause authentication failures. Privacy wrapping mutates `xdr_buf` pages and tail storage, so slack and page ownership assumptions are critical. Negative credential caching delays retries after expired keys and can affect authentication recovery.

## Test and Build Signals
Build requires `CONFIG_SUNRPC_GSS` and the generic object list in the Makefile. Runtime signals include `rpcgss` tracepoints for upcalls, context import, MIC/wrap failures, sequence numbers, and slack updates. Integration testing needs a running `gssd` or compatible pipefs user-space daemon and RPC clients using `krb5`, `krb5i`, or `krb5p`. Kerberos KUnit tests validate the mechanism functions this file calls but do not directly exercise pipefs upcall scheduling.
