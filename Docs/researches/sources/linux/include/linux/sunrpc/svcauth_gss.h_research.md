# Research: sources/linux/include/linux/sunrpc/svcauth_gss.h

## Purpose
Declares server-side RPCSEC_GSS initialization, per-net lifecycle, pseudoflavor registration, and flavor lookup helpers.

## Important APIs/data structures
`gss_svc_init()`, `gss_svc_shutdown()`, `gss_svc_init_net()`, `gss_svc_shutdown_net()`, `svcauth_gss_register_pseudoflavor()`, and `svcauth_gss_flavor()` are the exposed APIs.

## Control flow
Global and per-net initialization prepare server GSS caches/upcall state. Mechanism code registers pseudoflavors as auth domains, request auth maps domains to flavors, and shutdown removes per-net and global state.

## Dependencies
Depends on SUNRPC GSS API, server auth domains, net namespaces, and RPCSEC_GSS mechanism registration.

## Integration points
Used by NFSD and other SUNRPC servers that accept Kerberos-backed RPCSEC_GSS credentials.

## Risks
Pseudoflavor/domain lifetime and per-net cleanup must match active requests. Missing initialization prevents GSS-authenticated requests from resolving client identities.

## Test/build signals
Server GSS init/shutdown builds, NFSD krb5/krb5i/krb5p tests, netns teardown, and auth-domain refcount checks are useful signals.
