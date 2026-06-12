# Research: sources/linux/fs/afs/afs_vl.h

## Purpose
Defines AFS and YFS volume-location service constants, VL operation/error codes, volume entry flags, server flags, address query structures, and XDR volume-location records.

## Important APIs/data structures
- `AFS_VL_PORT`, `VL_SERVICE`, and `YFS_VL_SERVICE` define VL endpoints.
- `enum AFSVL_Operations` and `enum AFSVL_Errors` define VL RPC opcodes and errors.
- `struct afs_vldbentry` and `struct afs_uvldbentry__xdr` model volume database records.
- Flags such as `AFS_VLF_RWEXISTS`, `AFS_VLF_ROEXISTS`, `AFS_VLSF_ROVOL`, `AFS_VLSF_RWVOL`, `AFS_VLSF_UUID`, and `AFS_VLSF_DONTUSE` describe volume/server state.
- `struct afs_ListAddrByAttributes__xdr` supports address lookups by IP, index, or UUID.

## Control flow
No executable flow. The structures and constants are used by VL client and DNS/VL discovery paths.

## Dependencies
Depends on common AFS scalar types and XDR/endian conventions through includers.

## Integration points
`addr_list.c` uses `VL_SERVICE` and `AFS_VL_PORT` for parsed/DNS VL server lists. `cm_security.c` accepts RxRPC challenges for `VL_SERVICE` and `YFS_VL_SERVICE`.

## Risks
VLDB structures have fixed maximum server/type counts and name lengths; parser code must handle truncation and upgraded YFS limits. Misinterpreting flags can select wrong volume replicas.

## Test/build signals
VL client tests should decode VLDB entries with RW/RO/backup variants, UUID server references, ignored server flags, and YFS endpoint lists within `YFS_MAXENDPOINTS`.
