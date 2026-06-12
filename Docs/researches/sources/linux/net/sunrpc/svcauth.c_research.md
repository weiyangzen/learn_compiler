# Research: sources/linux/net/sunrpc/svcauth.c

## Purpose
`svcauth.c` provides the generic server-side RPC authentication dispatch layer. It maps authentication flavors to `auth_ops`, decodes the credential flavor, invokes flavor-specific accept/set-client/release methods, maps local client credentials for bypass paths, and manages named auth domains.

## Important APIs/Data Structures
- `authtab` is an RCU-protected table indexed by RPC auth flavor; built-in entries cover NULL, UNIX, and TLS.
- `struct auth_ops` instances provide `accept`, `set_client`, `release`, optional `pseudoflavor`, and domain release callbacks.
- `struct auth_domain` objects are stored in a hash table by name and reference counted with `kref`.
- Exported APIs include `svc_set_client`, `svc_auth_register`, `svc_auth_unregister`, `svc_auth_flavor`, `svcauth_map_clnt_to_svc_cred_local`, `auth_domain_put`, `auth_domain_lookup`, and `auth_domain_find`.

## Control Flow
`svc_authenticate` decodes the credential flavor from the request XDR stream, looks up the matching `auth_ops`, takes the module reference, initializes request credentials, stores the selected auth operation on the request, and calls the flavor's `accept` method. Later `svc_set_client` delegates client-domain assignment to the selected flavor.

After request processing, `svc_authorise` clears `rq_authop`, calls the flavor release method, and drops the module reference. Flavor registration uses an atomic compare-exchange to install a handler only if a slot is empty or already contains the same handler; unregister publishes NULL through RCU.

Auth domains are looked up by hashed name. `auth_domain_lookup` can atomically insert a newly allocated domain if no existing entry matches. `auth_domain_put` removes the final reference from the hash under lock and calls the flavor-specific release method.

## Dependencies
The file depends on XDR stream decoding, server request and credential structures, auth flavor constants, RCU, module references, user namespace ID mapping, hash helpers, and SunRPC tracepoints.

## Integration Points
- `svc.c` calls `svc_authenticate`, `svc_set_client` through program auth hooks, and `svc_authorise` during request dispatch.
- `svcauth_unix.c` supplies the built-in `svcauth_null`, `svcauth_unix`, and `svcauth_tls` operations and domain release behavior.
- `sunrpc_syms.c` calls `auth_domain_cleanup` at module teardown.
- Local NFS server paths can use `svcauth_map_clnt_to_svc_cred_local` to translate a client `cred` into `svc_cred`.

## Risks
- Flavor handler lifetime relies on successful `try_module_get` during RCU lookup and paired `module_put` in `svc_authorise`.
- Request paths must call `svc_authorise` after successful `svc_authenticate`, even on drop/close paths, to release credentials and auth modules.
- Auth domain cleanup only warns about leaked domains because release callbacks may live in unloaded modules.
- `auth_domain_lookup` can return the caller-supplied `new` object, transferring ownership to the table.
- Incorrect XDR stream position in flavor `accept` methods would break subsequent service dispatch.

## Test/Build Signals
- Build signals include built-in auth operation references and exported symbols.
- Runtime signals include successful NULL/UNIX/TLS flavor dispatch, bad flavor denial, dynamic auth flavor register/unregister behavior, and no auth domain leak warnings at teardown.
- Edge tests should cover malformed credential flavor fields, missing auth handlers, module reference failure, repeated domain lookup/insert races, and local credential namespace mapping.
