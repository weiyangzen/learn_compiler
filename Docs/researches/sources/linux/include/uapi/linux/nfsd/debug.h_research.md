# Research: sources/linux/include/uapi/linux/nfsd/debug.h

## Purpose
`debug.h` defines exported constants and structures for this Linux userspace ABI surface. It belongs to the NFS server UAPI and is consumed by nfsd control utilities, export/cache management, server stats, and kernel nfsd services. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPILINUX_NFSD_DEBUG_H` protects a header with 34 source lines, 1 direct includes, 13 exported macros, 0 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFSDDBG` (13).

Key structs/unions:
- None declared in this header.

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `NFSDDBG_SOCK` = `0x0001`
- `NFSDDBG_FH` = `0x0002`
- `NFSDDBG_EXPORT` = `0x0004`
- `NFSDDBG_SVC` = `0x0008`
- `NFSDDBG_PROC` = `0x0010`
- `NFSDDBG_FILEOP` = `0x0020`
- `NFSDDBG_AUTH` = `0x0040`
- `NFSDDBG_REPCACHE` = `0x0080`
- Plus 5 more macros in the source header.

## Control Flow
Runtime behavior lives in the NFS client, server, mount helpers, and RPC/XDR code outside this header. This file contributes protocol numbers, flag bits, fixed-size payload declarations, and mount option structures that those components serialize or interpret.

## Dependencies
Direct includes are `<linux/sunrpc/debug.h>`. The semantic dependencies are the NFS protocol implementation, RPC/XDR marshalling code, mount helpers, and server/client utilities that treat these values as stable ABI.

## Integration Points
Integrated by nfsd administration and observability paths. User tools and kernel nfsd code share `debug.h` for client tracking, export flags, debug masks, or statistics layout depending on the header.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For NFS, protocol constants and mount payloads also cross machine and version boundaries, so compatibility mistakes can surface as mount failures, export mismatches, ACL/idmap errors, or wire-protocol decode problems.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; NFS client/server build coverage; mount.nfs/nfsd utility compile coverage and NFS xfstests or connectathon-style protocol tests. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/nfsd/debug.h_research.md` and leaves checklist state unchanged.
