# Research: sources/linux/net/sunrpc/auth_gss/Makefile

## Purpose
This Makefile wires the RPCSEC_GSS client/server implementation, Kerberos mechanism module, and Kerberos KUnit tests into the kernel build based on SunRPC security configuration symbols.

## Important APIs and Data Structures
- `obj-$(CONFIG_SUNRPC_GSS) += auth_rpcgss.o` builds the main RPCSEC_GSS object.
- `auth_rpcgss-y` aggregates `auth_gss.o`, `gss_mech_switch.o`, `svcauth_gss.o`, `gss_rpc_upcall.o`, `gss_rpc_xdr.o`, and `trace.o`.
- `obj-$(CONFIG_RPCSEC_GSS_KRB5) += rpcsec_gss_krb5.o` builds the Kerberos mechanism.
- `rpcsec_gss_krb5-y` aggregates mechanism registration, MIC, unwrap, wrap, crypto, and key derivation sources.
- `obj-$(CONFIG_RPCSEC_GSS_KRB5_KUNIT_TEST) += gss_krb5_test.o` adds the KUnit test module.

## Control Flow
The build graph separates generic RPCSEC_GSS from the Kerberos mechanism. When `CONFIG_SUNRPC_GSS` is enabled, the generic auth flavor and service-side support are compiled. When `CONFIG_RPCSEC_GSS_KRB5` is enabled, the Kerberos mechanism registers itself with the generic GSS switch at module init. When the KUnit config is enabled, test vectors link against KUnit-visible Kerberos helpers.

## Dependencies
The Makefile depends on Kconfig symbols from SunRPC and RPCSEC_GSS Kerberos options. It assumes corresponding XDR and trace sources are available, even though those files are outside this work item.

## Integration Points
`auth_rpcgss.o` provides the `rpc-auth-6` module alias used by `auth.c` autoloading. `rpcsec_gss_krb5.o` provides `rpc-auth-gss-krb5*` aliases used by the GSS mechanism switch. `gss_krb5_test.o` depends on exported-for-KUnit symbols in the Kerberos implementation.

## Risks
Object grouping is part of the ABI between module autoload names and runtime registration. Moving a source to the wrong aggregate can break either generic GSS auth or Kerberos mechanism registration. Enabling tests without the expected KUnit visibility exports would fail to link. Missing `svcauth_gss.o`, `gss_rpc_xdr.o`, or `trace.o` would break the generic module even though those files are not in this subset.

## Test and Build Signals
Primary signals are successful kernel builds under `CONFIG_SUNRPC_GSS`, `CONFIG_RPCSEC_GSS_KRB5`, and `CONFIG_RPCSEC_GSS_KRB5_KUNIT_TEST`. KUnit registration in `gss_krb5_test.c` confirms the test object is linked when the test config is set.
