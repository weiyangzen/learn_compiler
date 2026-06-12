# Research: sources/linux/include/uapi/linux/nfs4.h

## Purpose
`nfs4.h` defines NFS protocol, mount, ACL, idmapping, client, or server constants shared across userspace utilities and kernel code. It belongs to the NFS protocol and mount UAPI and is consumed by mount.nfs, NFS client code, rpc/nfs protocol structures, and user/kernel mount option compatibility. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI_LINUX_NFS4_H` protects a header with 188 source lines, 1 direct includes, 131 exported macros, 0 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFS4` (103), `EXCHGID4` (13), `SEQ4` (11), `ACL4` (4).

Key structs/unions:
- None declared in this header.

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `NFS4_BITMAP_SIZE` = `3`
- `NFS4_VERIFIER_SIZE` = `8`
- `NFS4_STATEID_SEQID_SIZE` = `4`
- `NFS4_STATEID_OTHER_SIZE` = `12`
- `NFS4_STATEID_SIZE` = `(NFS4_STATEID_SEQID_SIZE + NFS4_STATEID_OTHER_SIZE)`
- `NFS4_FHSIZE` = `128`
- `NFS4_MAXPATHLEN` = `PATH_MAX`
- `NFS4_MAXNAMLEN` = `NAME_MAX`
- Plus 123 more macros in the source header.

## Control Flow
Runtime behavior lives in the NFS client, server, mount helpers, and RPC/XDR code outside this header. This file contributes protocol numbers, flag bits, fixed-size payload declarations, and mount option structures that those components serialize or interpret.

## Dependencies
Direct includes are `<linux/types.h>`. The semantic dependencies are the NFS protocol implementation, RPC/XDR marshalling code, mount helpers, and server/client utilities that treat these values as stable ABI.

## Integration Points
Integrated by NFS mount helpers, libc-visible mount structures, NFS protocol clients/servers, and RPC serialization code that need the constants and layouts from `nfs4.h` to stay ABI compatible.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For NFS, protocol constants and mount payloads also cross machine and version boundaries, so compatibility mistakes can surface as mount failures, export mismatches, ACL/idmap errors, or wire-protocol decode problems.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; NFS client/server build coverage; mount.nfs/nfsd utility compile coverage and NFS xfstests or connectathon-style protocol tests. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/nfs4.h_research.md` and leaves checklist state unchanged.
