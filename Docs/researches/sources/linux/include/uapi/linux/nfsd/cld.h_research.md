# Research: sources/linux/include/uapi/linux/nfsd/cld.h

## Purpose
`cld.h` defines exported constants and structures for this Linux userspace ABI surface. It belongs to the NFS server UAPI and is consumed by nfsd control utilities, export/cache management, server stats, and kernel nfsd services. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_NFSD_CLD_H` protects a header with 97 source lines, 1 direct includes, 3 exported macros, 1 enums, 6 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `CLD` (1), `NFS4` (1), `SHA256` (1).

Key structs/unions:
- `cld_name`
- `cld_princhash`
- `cld_clntinfo`
- `cld_msg`
- `cld_msg_v2`
- `cld_msg_hdr`

Key enums:
- `cld_command` with 6 entries, including `Cld_Create`, `Cld_Remove`, `Cld_Check`, `Cld_GraceDone`, `Cld_GraceStart`, plus 1 more

Representative macros and constants:
- `CLD_UPCALL_VERSION` = `2`
- `NFS4_OPAQUE_LIMIT` = `1024`
- `SHA256_DIGEST_SIZE` = `32`

## Control Flow
Runtime behavior lives in the NFS client, server, mount helpers, and RPC/XDR code outside this header. This file contributes protocol numbers, flag bits, fixed-size payload declarations, and mount option structures that those components serialize or interpret.

## Dependencies
Direct includes are `<linux/types.h>`. The semantic dependencies are the NFS protocol implementation, RPC/XDR marshalling code, mount helpers, and server/client utilities that treat these values as stable ABI.

## Integration Points
Integrated by nfsd administration and observability paths. User tools and kernel nfsd code share `cld.h` for client tracking, export flags, debug masks, or statistics layout depending on the header.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For NFS, protocol constants and mount payloads also cross machine and version boundaries, so compatibility mistakes can surface as mount failures, export mismatches, ACL/idmap errors, or wire-protocol decode problems.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; NFS client/server build coverage; mount.nfs/nfsd utility compile coverage and NFS xfstests or connectathon-style protocol tests. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/nfsd/cld.h_research.md` and leaves checklist state unchanged.
