# Research: sources/linux/include/trace/events/rpcgss.h

## Purpose
Defines the `rpcgss` trace system for RPCSEC_GSS client/server GSS-API operations, context lifecycle, sequence-number validation, gssd upcalls, pseudoflavor selection, and mechanism lookup failures.

## Important APIs/Data Structures
Exports symbolic enums for GSS services, GSS major status codes, and Kerberos pseudoflavors. Event classes cover client GSS API calls (`get_mic`, `verify_mic`, `wrap`, `unwrap`), credential context init/destroy, server GSS API calls, and server sequence-number classes. Standalone events include import context, wrap/unwrap failures, bad seqno, seqno, need-reencode, slack update, upcall message/result, context import data, createauth, and OID-to-mech failure.

## Control Flow
RPCSEC_GSS call sites pass `rpc_task`, `gss_cred`, `svc_rqst`, `rpc_gss_wire_cred`, and auth/context values. The tracepoints snapshot task/client IDs, XIDs, sequence numbers, remote addresses, principals, service/status symbols, slack sizes, window/expiry data, and upcall strings.

## Dependencies
Includes `linux/tracepoint.h` and `trace/misc/sunrpc.h`; depends on SUNRPC task/request formatting macros and RPC/GSS constants.

## Integration Points
NFS/RPC authentication code uses these events to diagnose client wrapping/unwrapping, server authentication, sequence windows, gssd communication, and security-mechanism selection under the `rpcgss` namespace.

## Risks
Trace output can include principals, remote addresses, upcall text, OIDs, and authentication timing details. Sequence and status fields need protocol context. Dynamic string lengths and context acceptor data must be handled carefully by callers.

## Test/Build Signals
Build signals are successful enum export and SUNRPC macro expansion. Runtime signals are GSS operation events during Kerberized RPC/NFS mounts, with symbolic GSS status/service and coherent XID/sequence values.
