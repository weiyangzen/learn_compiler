# Research: sources/linux/fs/nfsd/auth.c

## Purpose
This file applies export authentication and identity-squashing rules to the current NFSD worker credentials. It maps RPC request credentials into filesystem credentials used for local VFS operations.

## Important APIs/data structures
- `nfsexp_flags` selects export flags matching the RPC credential pseudoflavor.
- `nfsd_setuser` prepares and overrides current credentials for an NFSD request.
- Key inputs are `struct svc_cred`, `struct svc_export`, export flavor info, anon uid/gid, and request group info.

## Control flow
`nfsd_setuser` first reverts any old override, prepares new credentials, seeds fsuid/fsgid from the RPC request, then applies `NFSEXP_ALLSQUASH` or `NFSEXP_ROOTSQUASH`. It allocates or references group info, substitutes root groups with anonymous gid when needed, sorts copied groups, repairs invalid uid/gid to anonymous values, installs groups, and adjusts effective capabilities depending on whether the resulting fsuid is root. Finally it overrides current credentials.

## Dependencies
The file depends on Linux credential and group APIs, NFSD export state, capability helpers, and request credential structures from SunRPC/NFSD headers.

## Integration points
NFSD VFS operation paths call `nfsd_setuser` before touching exported files. Export flavor flags let security flavor-specific options override general export flags.

## Risks
Credential override correctness is security-critical. Root squash and all squash must consistently affect uid, gid, groups, and capabilities. Allocation failure must abort safely without installing partial credentials. Incorrect flavor flag selection could bypass export policy.

## Test/build signals
Runtime validation should cover AUTH_SYS and RPCSEC_GSS flavor-specific export flags, root squash, all squash, anonymous uid/gid fallback, supplementary group root squashing, invalid uid/gid handling, and capability changes for root vs non-root mapped users.
