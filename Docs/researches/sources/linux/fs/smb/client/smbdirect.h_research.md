# Research: sources/linux/fs/smb/client/smbdirect.h

## Purpose
`smbdirect.h` declares the CIFS-facing SMB Direct interface and provides compile-time stubs when SMB Direct support is disabled. It lets SMB2 code test RDMA availability, create/destroy/reconnect RDMA transport, send and receive messages, register RDMA memory, and print debug state without open-coding config guards at every call site.

## Important APIs/Data Structures
- `cifs_rdma_enabled(server)` expands to `((server)->rdma)` when `CONFIG_CIFS_SMB_DIRECT` is enabled and `0` otherwise.
- `struct smbd_connection` stores the active lower-level `struct smbdirect_socket *socket` when enabled; the disabled build defines an empty struct.
- Extern tunables mirror definitions in `smbdirect.c`: RDMA threshold, FRMR depth, keepalive interval, max receive/send sizes, credit targets, and receive credit maximum.
- Connection APIs: `smbd_get_connection`, `smbd_reconnect`, and `smbd_destroy`.
- Data/MR APIs: `smbd_recv`, `smbd_send`, `smbd_register_mr`, `smbd_mr_fill_buffer_descriptor`, and `smbd_deregister_mr`.
- Debug API: `smbd_debug_proc_show`.

## Control Flow
The header has conditional compile flow only. With SMB Direct enabled, it exposes real functions and state. Without it, most functions are inline stubs returning `-1`, `NULL`, or no-op behavior so non-RDMA builds compile while callers naturally reject RDMA paths.

## Dependencies
- It includes `../common/smbdirect/smbdirect_socket.h` only in enabled builds.
- Declarations reference CIFS server/request types, `struct msghdr`, `struct iov_iter`, SMB Direct buffer descriptors, memory-registration handles, and `struct seq_file`.

## Integration Points
- `smb2pdu.c` calls the MR helpers for read/write offload, guarded by `CONFIG_CIFS_SMB_DIRECT`.
- CIFS transport management calls lifecycle and send/receive functions through this header.
- Debug/proc code can call `smbd_debug_proc_show` regardless of build config.

## Risks
- Stub functions return generic `-1` instead of specific errno values, so callers must only reach them in paths already guarded by config or RDMA state.
- The enabled `struct smbd_connection` intentionally exposes only the socket pointer; code needing negotiated parameters must go through `smbd_get_parameters` in the implementation rather than assuming layout.
- Any signature change here must be mirrored in both real and stub declarations.

## Test/Build Signals
- Build both with and without `CONFIG_CIFS_SMB_DIRECT` to validate real declarations and stubs.
- Non-RDMA builds should have no unresolved SMB Direct symbols and should not attempt RDMA offload.
- RDMA builds should validate send/recv and MR APIs through SMB3 large I/O tests.
