# Research: sources/linux/net/sunrpc/auth_gss/gss_krb5_mech.c

## Purpose
`gss_krb5_mech.c` registers the Kerberos 5 GSS mechanism, defines supported Kerberos enctypes and pseudoflavors, imports user-space Kerberos security contexts, creates derived crypto transforms, and exposes the mechanism operations consumed by generic RPCSEC_GSS.

## Important APIs and Data Structures
- `supported_gss_krb5_enctypes[]` describes AES-SHA1, Camellia-CMAC, and AES-SHA2 enctypes selected by config.
- `gss_krb5_enctype_priority_list` is the comma-separated enctype preference string advertised to `gssd`.
- `gss_krb5_lookup_enctype()` maps enctype numbers to profile records.
- `gss_import_v2_context()` parses imported context flags, end time, sequence number, enctype, and session key.
- `gss_krb5_import_ctx_v2()` derives initiator/acceptor encryption, signing, and integrity keys and allocates crypto transforms.
- `gss_kerberos_ops` supplies import, MIC, wrap, unwrap, and delete callbacks to the GSS mechanism switch.
- `gss_kerberos_pfs[]` maps `krb5`, `krb5i`, and `krb5p` pseudoflavors to service levels.

## Control Flow
At module init, the file prepares the priority list and registers `gss_kerberos_mech` with `gss_mech_register()`. When a downcall imports a security context, the generic GSS layer calls `gss_krb5_import_sec_context()`, which allocates `krb5_ctx`, parses the serialized context, validates the enctype, copies the mechanism OID, derives subkeys for both initiator and acceptor directions, and installs crypto transforms. Runtime MIC/wrap/unwrap calls dispatch through the selected enctype's function pointers.

## Dependencies
This file depends on the kernel crypto API, SunRPC GSS/Kerberos public headers, internal GSS parsing helpers, key/crypto/wrap implementations from sibling files, KUnit visibility for lookup, and the mechanism switch registration API.

## Integration Points
`auth_gss.c` obtains this mechanism by pseudoflavor during auth creation and imports contexts through generic `gss_import_sec_context()`. `gss_mech_switch.c` uses the pseudoflavor table for client negotiation and server auth-domain registration. Module aliases support autoload by name, pseudoflavor, and OID.

## Risks
Context import receives serialized data from user-space gssd, so bounds and enctype validation are critical. Sequence number import rejects 64-bit values that cannot fit the legacy atomic field. Crypto transform allocation has multi-step cleanup paths that must avoid leaks and stale sensitive key material. Enctype availability is compile-time conditional; priority list construction and tests must tolerate missing profiles. Pseudoflavor mappings are externally visible wire/security semantics.

## Test and Build Signals
Build depends on `CONFIG_RPCSEC_GSS_KRB5` and optional enctype config symbols. KUnit uses `gss_krb5_lookup_enctype()` and skips unavailable enctypes. Runtime signals include successful module autoload via `rpc-auth-gss-krb5*`, mechanism registration, gssd upcall enctype negotiation, and successful `krb5`, `krb5i`, or `krb5p` RPC traffic.
