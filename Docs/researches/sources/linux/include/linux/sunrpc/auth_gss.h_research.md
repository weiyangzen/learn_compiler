# Research: sources/linux/include/linux/sunrpc/auth_gss.h

## Purpose
Defines client-side RPCSEC_GSS wire structures, service/procedure enums, and credential/context state.

## Important APIs/data structures
`RPC_GSS_VERSION`, `MAXSEQ`, `enum rpc_gss_proc`, `enum rpc_gss_svc`, `struct rpc_gss_wire_cred`, `struct rpc_gss_wire_verf`, `struct rpc_gss_init_res`, `struct gss_cl_ctx`, and `struct gss_cred` are the important definitions.

## Control flow
RPCSEC_GSS setup exchanges INIT/CONTINUE_INIT tokens, stores a wire context and mechanism context in `gss_cl_ctx`, then DATA calls use sequence numbers and selected NONE/INTEGRITY/PRIVACY service when marshalling, signing, or encrypting messages.

## Dependencies
Depends on RPC auth, server declarations for shared types, GSS API abstractions, XDR net objects, refcounts, spinlocks, and RCU.

## Integration points
Used by the client GSS auth flavor and NFS security paths that need Kerberos or other GSS mechanisms.

## Risks
Sequence tracking, context expiry, RCU pointer replacement, and upcall ownership are sensitive. `MAXSEQ` and wire structs must remain compatible with RFC 2203.

## Test/build signals
RPCSEC_GSS mount tests, gss upcall behavior, krb5i/krb5p data integrity/privacy tests, context expiry/refresh tests, and lockdep around sequence locks are useful signals.
