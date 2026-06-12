# Research: sources/linux/drivers/block/drbd/drbd_req.c

## Purpose

`drbd_req.c` implements the primary-side DRBD request lifecycle for upper-layer bios. It allocates `struct drbd_request`, decides whether I/O should go local, remote, or both, drives transfer-log and activity-log participation, centralizes request state transitions in `__req_mod()`, manages completion and retry behavior, and detects hung local or remote requests through a timer.

## Important APIs/data structures

- `drbd_req_new()` allocates and initializes `struct drbd_request` from an incoming bio, deriving operation bits (`RQ_WRITE`, `RQ_ZEROES`, `RQ_UNMAP`), interval metadata, list heads, and reference counters.
- `drbd_req_destroy()` is the final destructor. It removes the request from transfer-log lists and interval trees, updates bitmap/activity-log state for writes, and returns the object to `drbd_request_mempool`.
- `drbd_req_complete()` decides whether the master bio can be completed, computes success/failure from local and network outcomes, starts a new transfer-log epoch when the request closes the current one, and converts failed reads into postponed retries when applicable.
- `mod_rq_state()` is the low-level bit-transition engine. It updates `rq_state`, manages `completion_ref` and `kref`, maintains connection cursor pointers (`req_next`, `req_ack_pending`, `req_not_net_done`), accounts pending/ap-in-flight counters, and triggers completion or restart.
- `__req_mod()` is the high-level event-to-transition switch. It translates `enum drbd_req_event` values into `mod_rq_state()` operations, queueing, interval-tree insertion, barrier handling, resend logic, and retry/frozen-I/O behavior.
- Request-routing helpers:
  - `drbd_may_do_local_read()` checks whether local data is readable based on disk state and bitmap coverage.
  - `remote_due_to_read_balancing()` and `do_remote_read()` implement remote-read selection based on configuration and current counters.
  - `drbd_should_do_remote()` and `drbd_should_send_out_of_sync()` decide whether writes should replicate remotely or only advertise out-of-sync extents.
  - `drbd_process_write_request()` maps a write into barrier-only, full remote replication, or out-of-sync notification.
- Submission path helpers:
  - `drbd_request_prepare()` creates the request, clones a private bio when a local disk exists, and fast-paths activity-log admission when possible.
  - `drbd_send_and_submit()` is the core orchestration path for a prepared request.
  - `do_submit()` is the worker-backed slow path for requests that need activity-log transaction coordination or special handling such as discard/zeroes.
- `request_timer_fn()` scans oldest pending local and remote requests and applies configured disk/network timeout policy.

## Control flow

- Incoming bios enter through `drbd_submit_bio()`, which splits to queue limits, increments application-bio accounting, and calls `__drbd_make_request()`.
- `__drbd_make_request()` delegates to `drbd_request_prepare()`:
  - allocate request,
  - start I/O accounting,
  - clone a private local bio if a local device exists,
  - either return the request for fast-path submission or queue it on the submit worker.
- `drbd_send_and_submit()` performs the main routing decision under `req_lock`:
  - for writes, wait for conflicting writes to drain and possibly switch to ahead mode via `maybe_pull_ahead()`;
  - if DRBD is suspended, mark the request postponed;
  - for reads, decide local vs remote path with `do_remote_read()` and fail early if neither path can serve data;
  - assign the request to the current transfer-log epoch and insert it into the transfer log for non-empty requests;
  - for writes, decide remote replication or out-of-sync signaling with `drbd_process_write_request()`;
  - for remote reads, queue a read request on the sender workqueue;
  - if local I/O exists, register the request on pending-local lists and submit the cloned bio after dropping the spinlock.
- `__req_mod()` is the central state machine and is invoked from many contexts:
  - make-request path uses `TO_BE_SENT`, `TO_BE_SUBMITTED`, `QUEUE_FOR_NET_*`, and `QUEUE_AS_DRBD_BARRIER`;
  - local endio paths report `COMPLETED_OK`, read/write/discard failures, or `ABORT_DISK_IO`;
  - sender/receiver paths report `HANDED_OVER_TO_NETWORK`, peer ACK/NACK variants, `DATA_RECEIVED`, `BARRIER_ACKED`, and resend/restart events;
  - disconnect and freeze/restart paths use `CONNECTION_LOST_WHILE_PENDING`, `FAIL_FROZEN_DISK_IO`, `RESTART_FROZEN_DISK_IO`, and `RESEND`.
- `drbd_req_complete()` is reached when `completion_ref` drops to zero. It either:
  - completes the master bio,
  - converts failed reads into postponed retry work,
  - or leaves local-aborted requests alive until the late completion arrives.
- `do_submit()` handles backlog that could not use the fast path. It batches writes into activity-log transactions, parks blocked extents in a busy list, commits AL transactions, and then invokes `drbd_send_and_submit()` on the pending requests.
- `request_timer_fn()` monitors oldest pending local and network work and compares age against effective disk and network timeout thresholds derived from configuration.

## Dependencies

- Includes `drbd_int.h` and `drbd_req.h`, so it depends on DRBD core object definitions, workqueue callbacks, transfer-log structures, bitmap helpers, activity-log code, and request event/state declarations.
- Uses Linux block-layer APIs extensively: `bio_alloc_clone`, `bio_endio`, `bio_end_io_acct`, `bio_split_to_limits`, `submit_bio_noacct`, request op decoding, and block plug callbacks.
- Relies on DRBD helper functions defined elsewhere, including:
  - transfer-log and resend helpers (`tl_clear`, `tl_restart`, worker callbacks like `w_send_dblock`, `w_send_read_req`, `w_restart_disk_io`);
  - activity-log functions (`drbd_al_begin_io_fastpath`, `drbd_al_begin_io_nonblock`, `drbd_al_begin_io_commit`, `drbd_al_complete_io`);
  - bitmap and sync-state functions (`drbd_set_out_of_sync`, `drbd_set_in_sync`, `drbd_bm_count_bits`);
  - local-disk reference helpers (`get_ldev`, `put_ldev`, `get_ldev_if_state`);
  - counter/accounting helpers (`inc_ap_bio`, `dec_ap_bio`, `inc_ap_pending`, `dec_ap_pending`).

## Integration points

- Upper block-layer write/read submission reaches this file through `drbd_submit_bio()`.
- Sender workqueue callbacks consume the state prepared here via queued `req->w.cb` values such as `w_send_dblock`, `w_send_read_req`, and `w_send_out_of_sync`.
- `drbd_receiver.c` feeds remote acknowledgements and data replies back into `__req_mod()` using events like `WRITE_ACKED_BY_PEER`, `NEG_ACKED`, `POSTPONE_WRITE`, and `DATA_RECEIVED`.
- Local bio completion callbacks use the same event interface to report success or failure.
- Request timeout handling in `request_timer_fn()` ties into connection failure and local-disk timeout policy outside this file.

## Risks

- Correctness depends on `__req_mod()` remaining the single source of truth for state changes. Any out-of-band `rq_state` manipulation can break reference counting, list membership, or completion ordering.
- The request lifecycle mixes local completion, remote acknowledgement, epoch/barrier closure, and suspend/retry semantics. Misordered flag transitions can lead to double completion or leaked requests.
- Protocol A handling is intentionally optimistic: `HANDED_OVER_TO_NETWORK` may mark remote success before any explicit peer acknowledgement, which is a known data-risk tradeoff encoded in the state machine.
- Read retry behavior depends on requests remaining on transfer-log structures long enough to restart safely. Early removal or missed list cleanup would change semantics.
- Timeout detection is heuristic and depends on stored timestamps plus connection epoch state; comments already acknowledge possible false positives/negatives around barrier timing.

## Test/build signals

- The file is part of the kernel DRBD block driver and has no standalone test harness in this subset.
- Internal assertions (`D_ASSERT`) and explicit "Logic BUG" diagnostics provide runtime signals that the request state machine invariants are violated.
- Build signal is strong because this file touches many DRBD and block-layer interfaces; API drift would surface during kernel compilation.
- Useful runtime signals visible from the code are counters/stats updates (`read_cnt`, `writ_cnt`, `ap_in_flight`) and timeout warnings emitted by `request_timer_fn()`.
