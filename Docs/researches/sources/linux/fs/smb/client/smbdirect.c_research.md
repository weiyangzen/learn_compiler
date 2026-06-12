# Research: sources/linux/fs/smb/client/smbdirect.c

## Purpose
`smbdirect.c` adapts the CIFS client to the lower-level SMB Direct socket API. It creates, reconnects, destroys, sends, receives, and debugs RDMA-backed SMB transport connections and exposes memory registration helpers used by SMB3 RDMA read/write offload.

## Important APIs/Data Structures
- Tunable module/global parameters include `smbd_receive_credit_max`, `smbd_send_credit_target`, `smbd_max_send_size`, `smbd_max_fragmented_recv_size`, `smbd_max_receive_size`, `smbd_keep_alive_interval`, `smbd_max_frmr_depth`, and `rdma_readwrite_threshold`.
- Logging controls are `smbd_logging_class`, `smbd_logging_level`, `smbd_logging_needed`, `smbd_logging_vaprintf`, and the `log_*` macros.
- Connection lifecycle APIs include `smbd_get_connection`, `_smbd_get_connection`, `smbd_reconnect`, `smbd_destroy`, and `smbd_get_parameters`.
- Data path APIs include `smbd_recv`, `smbd_send`, and internal `smbd_post_send_full_iter`.
- RDMA memory APIs include `smbd_register_mr`, `smbd_mr_fill_buffer_descriptor`, and `smbd_deregister_mr`.
- Debug integration is provided by `smbd_debug_proc_show`.

## Control Flow
Connection creation first tries SMB Direct port 5445 with iWARP-only selection flags, then falls back to SMB port 445 with InfiniBand/RoCE selection flags. It builds initial SMB Direct socket parameters from module globals, creates a kernel socket, installs logging and kernel settings, sets the destination port, performs a synchronous RDMA connect, and stores the socket in `struct smbd_connection`.

Reconnect destroys any existing RDMA connection, then calls `smbd_get_connection` against the server destination address. On success it emits connect-done trace events and updates the server RDMA read/write threshold from negotiated parameters.

Send computes total SMB request length across one or more `struct smb_rqst`, checks it against negotiated maximum fragmented send size, batches metadata vectors and page iterators through `smbdirect_connection_send_single_iter`, flushes the batch, then waits for pending sends to drain. Receive checks connected state and delegates to `smbdirect_connection_recvmsg`.

RDMA memory registration delegates to lower-level `smbdirect_connection_register_mr_io`, and descriptor fill/deregister functions wrap lower-level MR helpers.

## Dependencies
- Public declarations from `smbdirect.h` and CIFS debug/protocol helpers.
- Lower-level SMB Direct socket namespace functions such as `smbdirect_socket_create_kern`, `smbdirect_socket_set_initial_parameters`, `smbdirect_connect_sync`, `smbdirect_connection_send_*`, `smbdirect_connection_recvmsg`, and MR helpers.
- Server state from `struct TCP_Server_Info`, especially `smbd_conn`, `dstaddr`, `rdma_readwrite_threshold`, `hostname`, and `conn_id`.
- Tracepoints used for RDMA connect success/failure.

## Integration Points
- `smb2pdu.c` uses the MR helpers for large unsigned/unencrypted read and write offload under `CONFIG_CIFS_SMB_DIRECT`.
- CIFS connection management calls `smbd_get_connection`, `smbd_reconnect`, and `smbd_destroy` when RDMA transport is configured.
- Proc/debug output calls `smbd_debug_proc_show` to append SMB Direct transport details.
- `smbdirect.h` provides stubbed no-op/error versions when SMB Direct is not built.

## Risks
- Address mutation sets the destination port directly inside the supplied sockaddr. Callers must not assume the original port is preserved across failed/fallback attempts.
- Send path relies on precise total-length accounting over request vectors and iterators; undercounting can violate negotiated fragmented send limits.
- Batched sends may return an earlier error only after flush or pending-send drain, so error precedence must remain intentional.
- RDMA MR lifetime is sensitive: delayed deregistration can exhaust limited MRs and cause I/O deadlock in retry paths.
- Module parameter values are bounded by hardware/negotiation later, but bad defaults or negotiated limits can reduce throughput or reject payloads.

## Test/Build Signals
- Build with `CONFIG_CIFS_SMB_DIRECT` and verify `MODULE_IMPORT_NS("SMBDIRECT")` resolves.
- Runtime tests should cover port 5445 success, fallback to 445, reconnect after disconnect, send/receive over RDMA, payload-size rejection, MR registration/fill/deregistration, and proc debug display.
- Interop testing should include iWARP and InfiniBand/RoCE capability restrictions because port selection applies different `SMBDIRECT_FLAG_PORT_RANGE_*` filters.
