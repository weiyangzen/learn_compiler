# Research: sources/linux/fs/nfsd/Kconfig

## Purpose
This Kconfig file defines Linux NFSD server feature selection: base server support, legacy NFSv2, ACL extensions, NFSv4, pNFS layouts, NFSv4.2 inter-server copy, security labels, legacy client tracking, and experimental POSIX draft ACLs.

## Important APIs/data structures
- `config NFSD` is the main tristate server option and selects core dependencies.
- Version/feature booleans include `NFSD_V2`, `NFSD_V2_ACL`, `NFSD_V3_ACL`, `NFSD_V4`, `NFSD_PNFS`, `NFSD_BLOCKLAYOUT`, `NFSD_SCSILAYOUT`, `NFSD_FLEXFILELAYOUT`, `NFSD_V4_2_INTER_SSC`, `NFSD_V4_SECURITY_LABEL`, `NFSD_LEGACY_CLIENT_TRACKING`, and `NFSD_V4_POSIX_ACLS`.
- Selects pull in shared facilities such as `NFS_COMMON`, `NFS_ACL_SUPPORT`, `GRACE_PERIOD`, `NFS_V4_2_SSC_HELPER`, `EXPORTFS_BLOCK_OPS`, and security/RPC dependencies.

## Control flow
There is no runtime flow. Kconfig dependency resolution determines which NFSD objects and shared helpers are built. Selecting higher-level features cascades into lower-level infrastructure such as lockd, SunRPC, exportfs, ACL helpers, and grace-period tracking.

## Dependencies
Base NFSD depends on networking, file locking, fsnotify, and multiuser support. NFSv4 depends on procfs and selects Kerberos/GSS and grace-period support. pNFS block/SCSI layouts depend on block support and exportfs block operations. Security labels depend on the Linux security framework.

## Integration points
`nfsd/Makefile` consumes these symbols to include specific objects. `nfs_common/Makefile` receives selected shared support. Userspace integration is through nfs-utils and exports configuration, as described in help text.

## Risks
Feature selection changes ABI and interoperability surface. Deprecated NFSv2 and legacy client tracking are intentionally discouraged. Flex file layout help explicitly warns it is for client testing rather than production. Experimental NFSv4 POSIX ACL support is based on an unratified draft and can affect interoperability.

## Test/build signals
Build validation should cover minimal `CONFIG_NFSD`, NFSD as module, NFSv4, each pNFS layout option, ACL options, SSC, security labels, and legacy tracking combinations. Runtime signals are server protocol advertisement, successful mounts from matching clients, and absence of unresolved symbols from selected shared helpers.
