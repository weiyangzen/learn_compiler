# Research: sources/linux/fs/nfsd/auth.h

## Purpose
This header declares the NFSD credential override entry point used to run filesystem operations as the authenticated NFS client user.

## Important APIs/data structures
- `nfsd_setuser(struct svc_cred *cred, struct svc_export *exp)` is the exported-internal function prototype.
- Inputs represent request credentials and the export policy that controls squashing and anonymous ids.

## Control flow
The header has no runtime flow. It provides the interface implemented in `auth.c`.

## Dependencies
Including files need definitions for `struct svc_cred` and `struct svc_export` from NFSD/SunRPC headers.

## Integration points
NFSD request handlers and VFS helpers include this header before applying credentials to local filesystem operations.

## Risks
The function is security-sensitive; signature or semantic changes must be coordinated with all NFSD VFS call sites.

## Test/build signals
Build signal is successful inclusion by NFSD auth and VFS code. Runtime validation is covered by tests of export identity mapping and root/all squash behavior.
