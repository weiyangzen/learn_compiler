# Research: sources/linux/include/uapi/linux/nfs.h

## Purpose
`nfs.h` defines NFS protocol, mount, ACL, idmapping, client, or server constants shared across userspace utilities and kernel code. It belongs to the NFS protocol and mount UAPI and is consumed by mount.nfs, NFS client code, rpc/nfs protocol structures, and user/kernel mount option compatibility. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI_LINUX_NFS_H` protects a header with 133 source lines, 1 direct includes, 22 exported macros, 2 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFS` (14), `NFSMODE` (8).

Key structs/unions:
- None declared in this header.

Key enums:
- `nfs_stat` with 70 entries, including `NFS_OK`, `NFSERR_PERM`, `NFSERR_NOENT`, `NFSERR_IO`, `NFSERR_NXIO`, plus 65 more
- `nfs_ftype` with 9 entries, including `NFNON`, `NFREG`, `NFDIR`, `NFBLK`, `NFCHR`, plus 4 more

Representative macros and constants:
- `NFS_PROGRAM` = `100003`
- `NFS_PORT` = `2049`
- `NFS_RDMA_PORT` = `20049`
- `NFS_MAXDATA` = `8192`
- `NFS_MAXPATHLEN` = `1024`
- `NFS_MAXNAMLEN` = `255`
- `NFS_MAXGROUPS` = `16`
- `NFS_FHSIZE` = `32`
- Plus 14 more macros in the source header.

## Control Flow
Runtime behavior lives in the NFS client, server, mount helpers, and RPC/XDR code outside this header. This file contributes protocol numbers, flag bits, fixed-size payload declarations, and mount option structures that those components serialize or interpret.

## Dependencies
Direct includes are `<linux/types.h>`. The semantic dependencies are the NFS protocol implementation, RPC/XDR marshalling code, mount helpers, and server/client utilities that treat these values as stable ABI.

## Integration Points
Integrated by NFS mount helpers, libc-visible mount structures, NFS protocol clients/servers, and RPC serialization code that need the constants and layouts from `nfs.h` to stay ABI compatible.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For NFS, protocol constants and mount payloads also cross machine and version boundaries, so compatibility mistakes can surface as mount failures, export mismatches, ACL/idmap errors, or wire-protocol decode problems.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; NFS client/server build coverage; mount.nfs/nfsd utility compile coverage and NFS xfstests or connectathon-style protocol tests. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/nfs.h_research.md` and leaves checklist state unchanged.
