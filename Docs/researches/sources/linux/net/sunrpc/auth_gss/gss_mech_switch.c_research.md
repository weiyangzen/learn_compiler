# Research: sources/linux/net/sunrpc/auth_gss/gss_mech_switch.c

## Purpose
`gss_mech_switch.c` is the generic GSS mechanism registry and dispatcher for SunRPC. It registers mechanisms, maps OIDs and pseudoflavors, creates service auth domains, imports security contexts, and forwards MIC/wrap/unwrap/delete operations to the selected mechanism implementation.

## Important APIs and Data Structures
- `registered_mechs` is the RCU-protected list of `struct gss_api_mech`.
- `gss_mech_register()` and `gss_mech_unregister()` manage mechanism lifecycle and service pseudoflavor setup.
- `gss_mech_get_by_name()`, `gss_mech_get_by_OID()`, and `gss_mech_get_by_pseudoflavor()` locate and module-pin mechanisms, autoloading modules as needed.
- `gss_mech_info2flavor()` and `gss_mech_flavor2info()` convert between RPCSEC_GSS tuples and pseudoflavors.
- `gss_pseudoflavor_to_service()`, `gss_pseudoflavor_to_datatouch()`, and `gss_service_to_auth_domain_name()` expose pseudoflavor metadata.
- `gss_import_sec_context()`, `gss_get_mic()`, `gss_verify_mic()`, `gss_wrap()`, `gss_unwrap()`, and `gss_delete_sec_context()` are mechanism-independent dispatch wrappers.

## Control Flow
Registration first creates service auth-domain names for each pseudoflavor and registers them with server-side GSS auth, then links the mechanism onto the RCU list. Lookup functions scan the list under RCU, pin the owning module, and optionally trigger module autoload by name, OID string, or pseudoflavor. Context import allocates a generic `gss_ctx`, pins the mechanism, then calls the mechanism's import callback. Subsequent per-message operations dereference `ctx_id->mech_type->gm_ops` and call through.

## Dependencies
This file depends on SunRPC auth/GSS/svcauth headers, OID formatting, module autoloading, RCU list primitives, auth-domain management, and RPCGSS tracepoints.

## Integration Points
Kerberos registers through this file in `gss_krb5_mech.c`. `auth_gss.c` uses pseudoflavor mapping and generic dispatch wrappers for client operation. Server-side code uses registered pseudoflavor auth domains and service-to-domain mapping. Generic `auth.c` calls `gss_mech_info2flavor()` and `gss_mech_flavor2info()` indirectly through `authgss_ops`.

## Risks
Module pinning and RCU list traversal must stay paired; use-after-unregister would be severe. Auth-domain allocation is per pseudoflavor, so partial registration failure must free all prior allocations. OID-to-module autoload depends on formatted OID strings matching module aliases. `gss_import_sec_context()` currently does not free the allocated `gss_ctx` if the mechanism import callback fails, so callers and changes around this path should be reviewed carefully for leak behavior.

## Test and Build Signals
Build signals come from generic GSS and mechanism modules linking against exported registry functions. Runtime signals include successful autoload of Kerberos modules, pseudoflavor negotiation, server auth-domain registration, and tracepoints for unknown OID lookup. Kerberos KUnit indirectly exercises mechanism lookup for compiled enctypes.
