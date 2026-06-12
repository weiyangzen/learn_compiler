# Research: sources/linux/fs/nfsd/nfs4xdr_gen.h

## Purpose

This generated header exposes the public XDR helper functions implemented in `nfs4xdr_gen.c`. It is the bridge between generated NFSv4.1 XDR type support and hand-written NFSD XDR code. Like the generated C file, it is produced by `xdrgen` from `../../Documentation/sunrpc/xdr/nfs4_1.x`, and the header states that manual edits will be lost.

The header does not implement logic. Its purpose is to include the generated type definitions and declare the selected decode/encode functions needed by local NFSD code.

## Important APIs/Data Structures

- Header guard: `_LINUX_XDRGEN_NFS4_1_DECL_H`.
- Includes:
  - `<linux/types.h>` for kernel fixed-width and boolean types.
  - `<linux/sunrpc/xdr.h>` for `struct xdr_stream`.
  - `<linux/sunrpc/xdrgen/_defs.h>` and `<linux/sunrpc/xdrgen/_builtins.h>` for generated helper definitions.
  - `<linux/sunrpc/xdrgen/nfs4_1.h>` for generated NFSv4.1 type declarations such as `fattr4_open_arguments`, `aclmodel4`, `aclscope4`, `posixacetag4`, and `posixaceperm4`.
- Declared decode/encode pairs:
  - `xdrgen_decode_fattr4_open_arguments` / `xdrgen_encode_fattr4_open_arguments`
  - `xdrgen_decode_fattr4_time_deleg_access` / `xdrgen_encode_fattr4_time_deleg_access`
  - `xdrgen_decode_fattr4_time_deleg_modify` / `xdrgen_encode_fattr4_time_deleg_modify`
  - `xdrgen_decode_aclmodel4` / `xdrgen_encode_aclmodel4`
  - `xdrgen_decode_aclscope4` / `xdrgen_encode_aclscope4`
  - `xdrgen_decode_posixacetag4` / `xdrgen_encode_posixacetag4`
  - `xdrgen_decode_posixaceperm4` / `xdrgen_encode_posixaceperm4`

All functions return `bool`, using `true` for successful stream processing and `false` for malformed input or encode failure.

## Control Flow

There is no runtime control flow in this header. Compile-time flow is straightforward: the guard prevents double inclusion, required kernel and generated headers are included, and prototypes are made visible to translation units such as `nfs4xdr.c`.

The declared functions are field-level XDR helpers. Callers own all protocol status mapping, buffer lifetime, object allocation, and feature gating.

## Dependencies

This header depends on generated SUNRPC xdrgen headers being available in the include path. In particular, `<linux/sunrpc/xdrgen/nfs4_1.h>` must define the generated NFSv4.1 aliases and structs used in the prototypes.

It also depends on the core SUNRPC XDR declaration of `struct xdr_stream` from `<linux/sunrpc/xdr.h>` and generated builtin helper declarations from the xdrgen include files.

## Integration Points

- Included by `sources/linux/fs/nfsd/nfs4xdr.c` to access generated helpers for POSIX ACL and newer attribute encoding/decoding.
- Included by `sources/linux/fs/nfsd/nfs4xdr_gen.c` as the matching declaration header for the generated implementations.
- The declared functions provide a stable local interface between the generated XDR subset and hand-written NFSD policy/error handling.

## Risks

- The header and implementation must be regenerated together. Prototype drift between `nfs4xdr_gen.h` and `nfs4xdr_gen.c` would cause compile failures or incorrect linkage.
- Because it is generated, direct edits are fragile and should be replaced by generator or source XDR specification changes.
- The `bool` API does not encode NFS-specific error reasons. Callers must translate `false` correctly based on whether they were decoding client input or encoding server output.
- The header exposes only a subset of generated helpers. Adding use of another generated type in hand-written code requires regenerating or extending the declarations consistently.

## Test/Build Signals

- A normal kernel/NFSD build should validate that all declared helpers are defined exactly once by `nfs4xdr_gen.c`.
- Builds with `CONFIG_NFSD_V4_POSIX_ACLS` should exercise the POSIX ACL helper prototypes through `nfs4xdr.c`.
- Header dependency tests should ensure the generated `<linux/sunrpc/xdrgen/nfs4_1.h>` remains available and compatible with these declarations.
- Regeneration checks should verify the generated header remains synchronized with the generated C file after XDR spec or generator changes.
