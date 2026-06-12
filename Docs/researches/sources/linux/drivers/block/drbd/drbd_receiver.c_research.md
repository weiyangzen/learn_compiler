# Research: sources/linux/drivers/block/drbd/drbd_receiver.c

## Purpose

`drbd_receiver.c` implements the remote-facing half of DRBD’s replication engine. It owns connection establishment and handshake, socket receive helpers, protocol packet decoding, mirrored-write and resync data ingestion, peer-request submission/completion, meta-socket ACK handling, epoch/barrier completion, and disconnect cleanup after network failure.

## Important APIs/data structures

- `struct packet_info` carries decoded packet metadata (`cmd`, `size`, `vnr`, `data`) used by both the data receiver and the ACK receiver.
- Page and peer-request allocation helpers:
  - `drbd_alloc_pages()` / `drbd_free_pages()` manage page chains from `drbd_buffer_page_pool`.
  - `drbd_alloc_peer_req()` / `drbd_free_peer_req()` / `drbd_free_peer_reqs()` allocate and release `struct drbd_peer_request` objects, including payload pages and digest buffers.
  - `drbd_finish_peer_reqs()` drains `device->done_ee`, runs completion callbacks such as `e_end_block()` or `e_end_resync_block()`, and frees peer requests.
- Socket and connection helpers:
  - `drbd_recv_short()`, `drbd_recv()`, `drbd_recv_all()`, and `drbd_recv_all_warn()` wrap kernel socket receive semantics and convert short reads into DRBD connection failure.
  - `drbd_try_connect()`, `prepare_listen_socket()`, `drbd_wait_for_connect()`, `connection_established()`, and `conn_connect()` implement DRBD’s dual-socket connection bootstrap.
  - `decode_header()` interprets protocol 80/95/100 packet headers into `packet_info`.
  - `drbd_do_features()` and `drbd_do_auth()` perform feature/version negotiation and optional HMAC challenge-response authentication.
- Epoch and write-ordering helpers:
  - `receive_Barrier()` records barrier numbers and advances epochs.
  - `drbd_may_finish_epoch()` decides when an epoch can send `P_BARRIER_ACK` and either recycle or destroy epoch objects.
  - `drbd_flush()` and `drbd_bump_write_ordering()` coordinate flush/drain behavior across devices in a connection.
- Peer data path helpers:
  - `read_in_block()` receives remote write or resync payloads, validates size/capacity, optionally verifies integrity digests, and builds a `drbd_peer_request`.
  - `drbd_submit_peer_request()` maps peer-request page chains into bios and submits them to the local backing device.
  - `receive_Data()`, `receive_DataReply()`, `receive_RSDataReply()`, and `recv_resync_read()` implement the main data and resync ingress paths.
  - `handle_write_conflicts()`, `wait_for_and_update_peer_seq()`, and sequence helpers enforce ordering and multi-primary conflict semantics.
- ACK/meta path helpers:
  - `got_BlockAck()`, `got_NegAck()`, `got_NegDReply()`, `got_BarrierAck()`, `got_IsInSync()`, and related handlers translate incoming meta packets into request-state transitions, bitmap updates, or resync bookkeeping.
  - `drbd_ack_receiver()` is the meta-socket receive loop and ping watchdog.
  - `drbd_send_acks_wf()` runs the ordered ACK sender workqueue and uses `drbd_finish_peer_reqs()` to emit ACKs after local completion.

## Control flow

- Connection setup starts in `drbd_receiver()`:
  - call `conn_connect()` repeatedly until a connection is established, permanently rejected, or the thread exits;
  - once connected, start a block plug, run `drbdd()` as the main data receive loop, then disconnect and clean up.
- `conn_connect()` builds the data and meta sockets:
  - prepare a listening socket,
  - concurrently attempt outgoing connects and accept incoming connects,
  - identify sockets by first packet (`P_INITIAL_DATA` vs `P_INITIAL_META`),
  - establish timeouts, `TCP_NODELAY`, buffer sizing, and priority,
  - negotiate protocol features with `drbd_do_features()`,
  - optionally authenticate with `drbd_do_auth()`,
  - send protocol/state/sizes/UUID sync information through `drbd_connected()`,
  - transition to `C_WF_REPORT_PARAMS`, start `ack_receiver`, and create the ordered `ack_sender` workqueue.
- `drbdd()` is the main data-socket dispatcher:
  - receive and decode a packet header,
  - validate expected fixed-header size and payload rules from `drbd_cmd_handler`,
  - receive fixed packet content,
  - invoke the packet-specific handler,
  - on any handler or transport error, request `C_PROTOCOL_ERROR`.
- Mirrored write processing in `receive_Data()` proceeds as:
  - resolve the target `peer_device`,
  - ensure a local backing device exists or immediately NEG_ACK and drain the payload,
  - receive the payload into a peer request via `read_in_block()`,
  - derive bio operation flags from wire flags and packet type,
  - attach the request to the current epoch and mark expected ACK behavior,
  - optionally enforce sequence ordering and write-conflict policy,
  - submit the peer request to the local disk.
- Peer-request completion is intentionally deferred:
  - local bio endio eventually moves peer requests onto `done_ee`,
  - `drbd_send_acks_wf()` drains `done_ee` through `drbd_finish_peer_reqs()`,
  - `e_end_block()` or `e_end_resync_block()` send the appropriate ACK/NACK, clear interval-tree membership, restart postponed conflicts if needed, and notify epoch completion through `drbd_may_finish_epoch()`.
- Remote read and resync reply flow:
  - `receive_DataReply()` finds the original local read request in `device->read_requests`, copies payload directly into its master bio via `recv_dless_read()`, then signals `DATA_RECEIVED` into the local request state machine.
  - `receive_RSDataReply()` either writes resync data locally through `recv_resync_read()` or drains and NEG_ACKs if no local disk is available.
- Meta-socket control flow in `drbd_ack_receiver()`:
  - process ping/ping-ack, state-change replies, write/read acknowledgements, barrier acknowledgements, resync progress packets, and negative replies using `ack_receiver_tbl`;
  - maintain ping timeout state and trigger `C_NETWORK_FAILURE` or `C_DISCONNECTING` on timeout/protocol error.
- `conn_disconnect()` and `drbd_disconnected()` perform teardown:
  - stop ACK receiver/sender,
  - close sockets,
  - wait for peer-request lists to drain,
  - flush sender workqueues,
  - clear transfer-log state, resync counters, and metadata copies,
  - persist bitmap state if a local disk exists,
  - assert that receive-side request lists are empty.

## Dependencies

- Depends on DRBD core headers `drbd_int.h`, `drbd_protocol.h`, `drbd_req.h`, and `drbd_vli.h`, plus Linux socket, block, memory, crypto, and workqueue APIs.
- Uses block-layer operations for flush, discard, zeroout, and bio submission (`submit_bio`, `blkdev_issue_discard`, `blkdev_issue_zeroout`, `bio_add_page`, `bio_alloc`).
- Integrates with DRBD internals defined outside this file:
  - request state machine helpers from `drbd_req.c` (`req_mod`, `__req_mod`, `complete_master_bio`);
  - sender workqueue callbacks and send helpers (`drbd_send_ack`, `drbd_send_b_ack`, `drbd_send_ping`, `drbd_send_protocol`, `conn_send_command`);
  - state machine and metadata helpers (`conn_request_state`, `_conn_request_state`, `drbd_send_sizes`, `drbd_send_uuids`, `drbd_send_current_state`, `drbd_md_sync`);
  - bitmap/resync helpers (`drbd_set_in_sync`, `drbd_set_out_of_sync`, `drbd_rs_complete_io`, `drbd_rs_failed_io`, `drbd_rs_cancel_all`).

## Integration points

- `drbd_req.c` is tightly coupled through ACK translation: `got_BlockAck()`, `got_NegAck()`, and `receive_DataReply()` convert network protocol outcomes into `enum drbd_req_event` transitions.
- Local disk endio for peer requests feeds back into this file’s ACK sender workflow, not directly into `drbd_req.c`.
- Connection state management bridges to the wider DRBD connection FSM through `conn_request_state()` and per-device startup in `drbd_connected()`.
- Activity around interval trees (`device->write_requests`, `device->read_requests`) links receive-side conflict detection with primary-side request tracking.
- Resync and online-verify paths share this file’s packet handlers, bitmap updates, and ACK machinery.

## Risks

- The file combines transport setup, protocol decoding, local-disk submission, and state-machine cleanup in one unit, which raises the cost of auditing cross-path invariants.
- Receive-side memory handling is sensitive: page-chain allocation, digest verification, and bio splitting all occur on hot replication paths and failures usually force reconnects.
- Multi-primary conflict resolution is subtle. `handle_write_conflicts()`, peer sequence tracking, and postponed/restart logic must align with `drbd_req.c` semantics to avoid lost writes or livelock.
- Epoch/barrier correctness is critical to write ordering and activity-log durability. Premature barrier ACKs would allow dirty extents to disappear from protection too early.
- Disconnect cleanup is intentionally heavy and order-dependent; missing a queue flush or list drain would leave stale peer requests, wrong counters, or bitmap drift after reconnection.

## Test/build signals

- The file is kernel-driver code with no standalone tests in this subset, but it contains strong runtime diagnostics: `D_ASSERT`, explicit protocol-size checks, digest mismatch logs, timeout logs, and connection-state transitions on error.
- Successful build requires alignment with Linux networking, crypto, and block APIs plus DRBD internal interfaces, so compile-time breakage is a meaningful signal of interface drift.
- Runtime observability exposed by the code includes connection/handshake logs, flush fallback logs, concurrent-write alerts, timeout warnings, and the final emptiness assertions in disconnect cleanup.
