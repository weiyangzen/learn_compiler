# Research: sources/linux/drivers/scsi/libfc/fc_exch.c

## Purpose
Implements libfc Fibre Channel exchange and sequence management, including XID allocation, frame send/receive routing, timeouts, aborts, recovery qualifiers, and exchange-manager lifecycle.

## Important APIs/Data Structures
Exports sequence and exchange APIs such as `fc_seq_send`, `fc_seq_start_next`, `fc_seq_set_resp`, `fc_seq_exch_abort`, `fc_exch_done`, `fc_seq_els_rsp_send`, `fc_seq_assign`, `fc_seq_release`, `fc_exch_mgr_reset`, `fc_exch_update_stats`, `fc_exch_mgr_add`, `fc_exch_mgr_del`, `fc_exch_mgr_list_clone`, `fc_exch_mgr_alloc`, `fc_exch_mgr_free`, `fc_exch_recv`, `fc_exch_init`, `fc_setup_exch_mgr`, and `fc_destroy_exch_mgr`. Core private structures are `struct fc_exch_pool`, `struct fc_exch_mgr`, and `struct fc_exch_mgr_anchor`.

## Control Flow
Outbound sends allocate an exchange from a matching manager, set FC addresses and sequence state, send through the local port `frame_send` callback, and arm a timeout if requested. Inbound frames are routed by EOF, frame type, EX_CTX/SEQ_CTX, and XID to BLS handling, response handling, or new request handling. Timeouts invoke response callbacks with errors and may send ABTS. ABTS, REC, and RRQ paths manage abnormal completion and recovery qualifiers before deleting or reusing XIDs.

## Dependencies
Depends on libfc local-port, frame, rport, and FCP helpers, Fibre Channel FC-2/ELS/BLS definitions, per-CPU allocation, mempools, slab caches, spinlocks, delayed workqueues, krefs, and SCSI FC host statistics.

## Integration Points
`fc_exch_recv` is the receive demultiplexer used by local ports. `fc_exch_seq_send` underpins ELS/CT and FCP sends. Exchange managers are attached to `lport->ema_list`, allowing low-level drivers to add matching managers for offload ranges while the default manager handles ordinary traffic.

## Risks
Reference counts are subtle because exchanges can be held by pool membership, callers, timers, response callbacks, and recovery qualifiers. Lock ordering between pool locks and exchange locks must be preserved. XID-to-CPU mapping depends on `fc_cpu_mask` and range alignment. Incorrect completion handling can double-delete exchanges, leak quarantined slots, or call response handlers after teardown.

## Test/Build Signals
Build with `CONFIG_LIBFC`. Exercise outbound exchange allocation, XID exhaustion, inbound request/response/BLS routing, class-ack paths, timeout and ABTS behavior, REC/RRQ recovery, manager reset/free, offload manager matching, DDP setup/teardown, stats updates, and module setup/cleanup of the exchange cache and workqueue.
