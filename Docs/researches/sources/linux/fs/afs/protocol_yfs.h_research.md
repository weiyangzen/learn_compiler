# Research: sources/linux/fs/afs/protocol_yfs.h

## Purpose
`protocol_yfs.h` defines YFS service identifiers, operation numbers, XDR wire structures, volume/lock enums, and fileserver capability bits used by the AFS client when talking to YFS-compatible services.

## Important APIs/Data Structures
- `YFS_FS_SERVICE` and `YFS_CM_SERVICE` identify YFS fileserver and callback-manager services.
- `enum YFS_CM_Operations` and `enum YFS_FS_Operations` define callback and fileserver RPC opcodes.
- Packed XDR structs include `yfs_xdr_u64`, `yfs_xdr_vnode`, `yfs_xdr_YFSFid`, `yfs_xdr_YFSFetchStatus`, `yfs_xdr_YFSCallBack`, `yfs_xdr_YFSStoreStatus`, `yfs_xdr_YFSVolSync`, and volume status structs.
- `xdr_to_u64()` and `u64_to_xdr()` convert between host 64-bit values and split big-endian XDR fields.
- `enum yfs_volume_type`, `enum yfs_lock_type`, and `YFS_VICED_CAPABILITY_*` define YFS-specific values.

## Control Flow
The only executable pieces are inline 64-bit XDR conversion helpers. The rest is declarative protocol metadata used while marshaling and unmarshaling YFS RPCs.

## Dependencies
The header assumes kernel endian conversion helpers such as `htonl()`/`ntohl()` and fixed-width big-endian types. It uses packed wire layouts, so compiler structure layout matters.

## Integration Points
`rxrpc.c` binds the callback socket to `YFS_CM_SERVICE`. Server and VL probing set `AFS_SERVER_FL_IS_YFS`/`AFS_VLSERVER_FL_IS_YFS`, and operation tables in other AFS client files dispatch to `yfs_fs_*` functions declared in `internal.h`. `super.c` and `validation.c` consume YFS volume status via operation callbacks.

## Risks
Packed wire structures must match YFS XDR exactly; field order or endian mistakes would corrupt RPC exchange. Operation-number mismatches could cause `RXGEN_OPCODE`/unsupported-operation paths. Lock enum negative values must be handled carefully when serialized.

## Test/Build Signals
Build signal is successful compilation of YFS client code against these structures. Runtime validation requires YFS-capable servers: service binding, callback receipt, FetchStatus/FetchData/StoreData, volume status, lock operations, and enhanced rename/remove feature fallback.
