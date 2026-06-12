# Research: sources/linux/net/sunrpc/Kconfig

## Purpose

`net/sunrpc/Kconfig` defines configuration symbols for the kernel SunRPC subsystem, RPCSEC GSS/Kerberos support, debugging, backchannel/swap support, KUnit tests, and RPC-over-RDMA transport.

## Important APIs and Data Structures

- `SUNRPC` is the base tristate symbol and depends on `MULTIUSER`.
- `SUNRPC_GSS` enables generic GSS support and selects `OID_REGISTRY`.
- `RPCSEC_GSS_KRB5` and its enctype options select crypto dependencies for Kerberos authentication.
- `RPCSEC_GSS_KRB5_KUNIT_TEST` enables Kerberos KUnit tests.
- `SUNRPC_DEBUG` and `SUNRPC_DEBUG_TRACE` control rpcdebug/sysctl/debugfs and trace-buffer logging.
- `SUNRPC_XPRT_RDMA` enables the RPC-over-RDMA transport and selects `SG_POOL`.

## Control Flow

Kconfig uses dependency and select relationships to ensure crypto, tracing, debugfs, GSS, RDMA, and address-translation support are present before related SunRPC features can build. Defaults enable common Kerberos AES/SHA1 support and prefer RDMA when both SunRPC and InfiniBand are enabled.

## Dependencies

The file ties SunRPC to `MULTIUSER`, `CRYPTO`, specific cipher/hash algorithms, `KUNIT`, `SYSCTL`, `DEBUG_FS`, `TRACING`, `INFINIBAND`, and `INFINIBAND_ADDR_TRANS`.

## Integration Points

NFS client/server and other RPC users depend on these symbols to compile SunRPC core, authentication, debugging, and RDMA transport support. The local Makefile consumes these symbols to include core objects, `auth_gss/`, and `xprtrdma/`.

## Risks

Crypto option dependencies must match the algorithms required by the Kerberos mechanism; missing selects produce runtime authentication failures or build errors. Debug trace support can generate high-volume tracing and warnings, as noted in the help text. RDMA defaults can pull in additional transport code on systems with InfiniBand enabled.

## Test and Build Signals

Build matrices should cover SunRPC built-in, module, and disabled; Kerberos with each enctype family; KUnit tests; debug on/off; and RPC-over-RDMA as built-in/module. Runtime signals include NFS mount/authentication tests, rpcdebug operation, trace-buffer debug output when enabled, Kerberos KUnit TAP output, and RDMA transport load/use.
