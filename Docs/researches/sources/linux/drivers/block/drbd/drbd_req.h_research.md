# Research: sources/linux/drivers/block/drbd/drbd_req.h

## Purpose

`drbd_req.h` defines the request-state contract shared by DRBD request producers, completion paths, and network receive/ack code. It documents the lifecycle assumptions for `struct drbd_request`, enumerates the events that drive request state changes, encodes the bit-level request state machine, and exposes helper wrappers around `__req_mod()` so callers can update request state while preserving lock and completion rules.

## Important APIs/data structures

- `enum drbd_req_event` is the canonical event vocabulary for request lifecycle transitions. It spans creation intent (`TO_BE_SENT`, `TO_BE_SUBMITTED`), queueing (`QUEUE_FOR_NET_WRITE`, `QUEUE_FOR_NET_READ`, `QUEUE_AS_DRBD_BARRIER`), peer/network outcomes (`RECV_ACKED_BY_PEER`, `WRITE_ACKED_BY_PEER`, `NEG_ACKED`, `BARRIER_ACKED`), local completion outcomes, retry/suspend control, and conflict handling (`POSTPONE_WRITE`, `CONFLICT_RESOLVED`).
- `enum drbd_req_state_bits` defines the packed state model used in `rq_state`. It separates local progress bits, network progress bits, request type bits (`RQ_WRITE`, `RQ_UNMAP`, `RQ_ZEROES`), activity-log membership, unplug hints, postponed/suspended completion state, and expected-ack markers.
- The `RQ_*` macros are the public bit masks consumers use instead of raw bit positions. `RQ_LOCAL_MASK` and `RQ_NET_MASK` provide grouped predicates used throughout the implementation.
- `struct bio_and_error` is a small stack carrier used so `__req_mod()` can decide whether a master bio is ready for completion while deferring `bio_endio()` until after locks are dropped.
- Exported functions:
  - `__req_mod()` is the core state machine entry point.
  - `_req_mod()` wraps `__req_mod()` for callers that already manage locking or list traversal and want automatic post-lock completion handling.
  - `req_mod()` acquires `resource->req_lock`, calls `__req_mod()`, then completes the master bio outside the spinlock.
  - Other externs (`start_new_tl_epoch`, `drbd_req_destroy`, `request_timer_fn`, `tl_restart`, `_tl_restart`, `tl_abort_disk_io`, `drbd_restart_request`, `drbd_should_do_remote`) expose adjacent request-lifecycle helpers implemented elsewhere.

## Control flow

- The header’s comments describe `struct drbd_request` as a primary-node object representing block-layer I/O from above DRBD.
- A request is expected to move through a fixed sequence of intentions and outcomes:
  - decide local submit and/or remote send,
  - join transfer-log and conflict-detection structures,
  - enter local disk and/or network paths,
  - receive positive, negative, synthetic, or retry-style outcomes,
  - eventually complete upper-layer I/O and free bookkeeping.
- The state-bit layout is intentionally non-atomic and assumes callers frequently need to inspect connection state and related lists under `req_lock`.
- The inline wrappers encode an important control-flow invariant: state transitions happen under lock, but master bio completion must happen after the lock is released.

## Dependencies

- Pulls in kernel module/slab/DRBD headers plus `drbd_int.h`, so its types depend on broader DRBD core definitions such as `struct drbd_request`, `struct drbd_device`, `struct drbd_peer_device`, `union drbd_dev_state`, and workqueue/list infrastructure.
- Assumes Linux block-layer `struct bio` semantics and DRBD transfer-log/epoch concepts even though those details are implemented in `drbd_req.c` and other DRBD files.

## Integration points

- `drbd_req.c` is the primary implementation target for this header: it implements `__req_mod()`, completion helpers, request destruction, timer handling, and make-request submission flow against these enums and masks.
- `drbd_receiver.c` consumes the event model to translate protocol acknowledgements and remote read replies into request-state transitions.
- Sender, retry, and transfer-log code rely on the same event and bit vocabulary to keep network send, resend, and cleanup behavior coherent.
- Inline wrappers make this header a behavioral boundary: callers are expected to use `req_mod()` or `_req_mod()` rather than open-code completion decisions.

## Risks

- The request state machine is compact and heavily overloaded; many meanings are encoded in bit combinations rather than separate typed states, which raises audit difficulty and makes illegal combinations easy to create if callers bypass helpers.
- Comments explicitly note historical conflicts around `RQ_NET_QUEUED` and transfer-log cleanup; the header preserves those semantics but does not enforce them.
- The contract relies on strict lock discipline. Misuse of `__req_mod()` without the expected lock/completion pattern can cause double completion, premature frees, or requests lingering in conflict trees.
- Several events represent policy rather than pure state transition (`POSTPONE_WRITE`, `FAIL_FROZEN_DISK_IO`, `RESEND`), so readers must correlate them with implementation sites to understand side effects fully.

## Test/build signals

- The file is a pure header with no standalone build behavior.
- Build-time signal comes from successful inclusion in `drbd_req.c` and `drbd_receiver.c`; any enum/macro drift would surface as compiler failures or logic mismatches in those compilation units.
- Runtime confidence depends on the assertions and logic checks in `drbd_req.c`, because the header itself only defines the contract.
