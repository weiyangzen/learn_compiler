# Research: sources/linux/include/uapi/linux/nfs2.h

## Purpose
`nfs2.h` defines NFS protocol, mount, ACL, idmapping, client, or server constants shared across userspace utilities and kernel code. It belongs to the NFS protocol and mount UAPI and is consumed by mount.nfs, NFS client code, rpc/nfs protocol structures, and user/kernel mount option compatibility. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_LINUX_NFS2_H` protects a header with 68 source lines, 0 direct includes, 35 exported macros, 1 enums, 1 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFSPROC` (18), `NFS2` (9), `NFS2MODE` (8).

Key structs/unions:
- `nfs2_fh`

Key enums:
- `nfs2_ftype` with 9 entries, including `NF2NON`, `NF2REG`, `NF2DIR`, `NF2BLK`, `NF2CHR`, plus 4 more

Representative macros and constants:
- `NFS2_PORT` = `2049`
- `NFS2_MAXDATA` = `8192`
- `NFS2_MAXPATHLEN` = `1024`
- `NFS2_MAXNAMLEN` = `255`
- `NFS2_MAXGROUPS` = `16`
- `NFS2_FHSIZE` = `32`
- `NFS2_COOKIESIZE` = `4`
- `NFS2_FIFO_DEV` = `(-1)`
- Plus 27 more macros in the source header.

## Control Flow
Runtime behavior lives in the NFS client, server, mount helpers, and RPC/XDR code outside this header. This file contributes protocol numbers, flag bits, fixed-size payload declarations, and mount option structures that those components serialize or interpret.

## Dependencies
No direct `#include` dependencies are declared beyond the include guard. The semantic dependencies are the NFS protocol implementation, RPC/XDR marshalling code, mount helpers, and server/client utilities that treat these values as stable ABI.

## Integration Points
Integrated by NFS mount helpers, libc-visible mount structures, NFS protocol clients/servers, and RPC serialization code that need the constants and layouts from `nfs2.h` to stay ABI compatible.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For NFS, protocol constants and mount payloads also cross machine and version boundaries, so compatibility mistakes can surface as mount failures, export mismatches, ACL/idmap errors, or wire-protocol decode problems.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; NFS client/server build coverage; mount.nfs/nfsd utility compile coverage and NFS xfstests or connectathon-style protocol tests. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/nfs2.h_research.md` and leaves checklist state unchanged.
