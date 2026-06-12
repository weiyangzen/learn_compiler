# Research: sources/linux/include/linux/sunrpc/gss_api.h

## Purpose
Defines the mechanism-independent in-kernel GSS API abstraction used by RPCSEC_GSS clients and servers.

## Important APIs/data structures
`struct gss_ctx`, `rpcsec_gss_oid`, `rpcsec_gss_info`, `pf_desc`, `gss_api_mech`, and `gss_api_ops` are central. APIs import/delete contexts, get/verify MICs, wrap/unwrap XDR buffers, convert pseudoflavors, register mechanisms, and look up mechanism descriptors by OID, name, or pseudoflavor.

## Control flow
Mechanism modules register a `gss_api_mech` and operation table. RPCSEC_GSS imports a context token, then calls mechanism ops to sign, verify, encrypt, decrypt, and eventually delete the context; pseudoflavor helpers map wire security tuples to kernel auth flavors.

## Dependencies
Depends on XDR buffers, RPC message protocol types, UIO/page data, module ownership, auth domains, and GSS mechanism implementations such as krb5.

## Integration points
Shared by client `auth_gss`, server `svcauth_gss`, and Kerberos mechanism code.

## Risks
Mechanism reference counts and module ownership must be correct. Pseudoflavor mappings control service level and data-touch behavior. Wrap/unwrap offsets must match XDR layout or data integrity/privacy fails.

## Test/build signals
Mechanism registration tests, RPCSEC_GSS krb5/krb5i/krb5p traffic, context import/delete leak checks, and MIC/wrap interoperability tests are important signals.
