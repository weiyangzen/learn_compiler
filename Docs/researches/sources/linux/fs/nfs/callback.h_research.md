# Research: sources/linux/fs/nfs/callback.h

## Purpose
`callback.h` defines the shared NFSv4 callback protocol data model used by callback service setup, XDR decode/encode, and callback procedure handlers. It names callback procedure numbers, argument/result structs, callback masks, and public callback entry points.

## Important APIs/Data Structures
- `struct cb_process_state` carries callback execution context: matched `nfs_client`, backchannel slot, network namespace, minor version, duplicate-reply-cache status, and referring-call count.
- Compound structs `cb_compound_hdr_arg` and `cb_compound_hdr_res` model NFSv4 callback COMPOUND headers.
- Operation structs cover GETATTR, RECALL, SEQUENCE, RECALL_ANY, RECALL_SLOT, LAYOUTRECALL, DEVICE_NOTIFY, NOTIFY_LOCK, and optionally OFFLOAD.
- `RCA4_TYPE_MASK_*` constants define server recall-any object masks for delegations and layouts.
- Declared handlers include `nfs4_callback_getattr()`, `nfs4_callback_recall()`, `nfs4_callback_sequence()`, `nfs4_callback_layoutrecall()`, and other callback operations.
- Callback service entry points are `nfs_callback_up()` and `nfs_callback_down()`.

## Control Flow
1. `callback_xdr.c` decodes a callback COMPOUND into these argument structs.
2. `callback_proc.c` receives the decoded structs and `cb_process_state`, performs NFS client state changes, and fills result structs.
3. `callback_xdr.c` encodes result structs back into callback replies.
4. `callback.c` starts or stops the service using the declared service lifecycle APIs.

## Dependencies
- SUNRPC service declarations from `<linux/sunrpc/svc.h>`.
- NFS-specific types such as `nfs_fh`, `nfs4_stateid`, `nfs4_sessionid`, `pnfs_layout_range`, `nfs_fsid`, and `nfs_writeverf`.
- Kernel configuration gates: most service lifecycle declarations require `CONFIG_NFS_V4`, and offload callback support requires `CONFIG_NFS_V4_2`.

## Integration Points
- This header is the contract between callback service lifecycle (`callback.c`), callback business logic (`callback_proc.c`), and XDR dispatch (`callback_xdr.c`).
- Delegation and pNFS code receive callback-induced actions through the declared callback handlers.
- Slot/backchannel constants constrain NFSv4.1 callback concurrency to one slot.

## Risks
- The structs directly reflect wire protocol expectations; field order or type mismatches would break XDR decode/encode symmetry.
- `cb_process_state` ownership is subtle: `cps->clp` is reference-managed by compound/sequence processing and `cps->slot` must be freed after processing.
- Mask constants must stay aligned with NFSv4 protocol definitions and procedure logic in `callback_proc.c`.

## Test/Build Signals
- Compile with and without `CONFIG_NFS_V4_2` to validate optional offload declarations.
- Protocol tests should verify all declared operation structs are correctly populated by XDR decode and consumed by procedure handlers.
