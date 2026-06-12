# Research: sources/linux/fs/nfs_common/Makefile

## Purpose
This Makefile selects shared NFS client/server support objects based on kernel configuration. It builds common ACL, LOCALIO, grace-period, server-side-copy, and status translation helpers.

## Important APIs/data structures
- `obj-$(CONFIG_NFS_ACL_SUPPORT) += nfs_acl.o` builds `nfsacl.o`.
- `obj-$(CONFIG_NFS_COMMON_LOCALIO_SUPPORT) += nfs_localio.o` builds `nfslocalio.o` and `localio_trace.o`.
- `obj-$(CONFIG_GRACE_PERIOD) += grace.o`.
- `obj-$(CONFIG_NFS_V4_2_SSC_HELPER) += nfs_ssc.o`.
- `obj-$(CONFIG_NFS_COMMON) += common.o`.
- `CFLAGS_localio_trace.o += -I$(src)` allows trace include resolution.

## Control flow
There is no runtime control flow. Kbuild expands config-dependent object lists and links selected helpers into the kernel or modules that require them.

## Dependencies
The file depends on Kbuild semantics and the related Kconfig symbols selected by NFS client and NFSD configuration.

## Integration points
`nfsd/Kconfig` selects `NFS_COMMON` for server support and `NFS_ACL_SUPPORT` for ACL extensions. NFS client and LOCALIO configs select the corresponding shared objects. Trace generation depends on compiling `localio_trace.o` with the local include path.

## Risks
Misconfigured object grouping can omit exported symbols needed by client/server modules or create unwanted dependencies between NFS and NFSD. LOCALIO trace include paths are sensitive because trace headers include themselves through `TRACE_INCLUDE_PATH`.

## Test/build signals
Build validation should cover combinations with and without ACL support, LOCALIO support, grace periods, NFSv4.2 SSC helper, and base NFS common support. Link failures for exported helpers are the main signal.
