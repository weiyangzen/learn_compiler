# Research: sources/linux/fs/afs/afs_fs.h

## Purpose
Defines AFS file-server service constants, file-server operation numbers, and selected file-server abort/error codes.

## Important APIs/data structures
- `AFS_FS_PORT` and `FS_SERVICE` identify the file-server RxRPC endpoint.
- `enum AFS_FS_Operations` maps operation names such as `FetchData`, `StoreData`, `FetchStatus`, `RemoveFile`, `CreateFile`, `MakeDir`, `GiveUpCallBacks`, and extended 64-bit calls to numeric opcodes.
- `enum AFS_FS_Errors` defines server abort codes including salvage, no-vnode, no-volume, volume-offline, quota, busy, moved, and lock errors.

## Control flow
No executable flow. Constants drive client RPC construction and error translation in other files.

## Dependencies
Protocol-level constants are used with RxRPC and XDR marshalling code in the full AFS client.

## Integration points
`addr_list.c` uses `FS_SERVICE` contextually for server address services. `cm_security.c` accepts challenges from `FS_SERVICE` and uses file-server service IDs to create callback security appdata.

## Risks
Opcode or abort-code drift breaks compatibility and error mapping. Some operation families have legacy and 64-bit variants; callers must choose the correct one for file sizes and server capability.

## Test/build signals
RPC-level tests should assert generated opcodes and translated abort codes match expected protocol values.
