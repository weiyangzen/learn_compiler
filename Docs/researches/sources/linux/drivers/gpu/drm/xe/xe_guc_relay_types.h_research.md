# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_relay_types.h

## Purpose
Defines `struct xe_guc_relay`, the state container for VF/PF relay communication over GuC.

## Important APIs/Data Structures
- `lock` protects internal relay state.
- `worker` dispatches incoming action messages outside CTB lock context.
- `pending_relays` tracks outbound requests awaiting responses.
- `incoming_actions` queues received action messages for worker handling.
- `pool` supplies bounded transaction buffers.
- `last_rid` stores the last generated relay ID.
- `diag_ratelimit` throttles diagnostic messages.

## Control Flow
The header has no executable code, but the fields define the relay control model: outbound transactions wait on `pending_relays`, inbound work drains `incoming_actions`, and allocation uses a preinitialized mempool to support atomic incoming contexts.

## Dependencies
Includes mempool, ratelimit, spinlock, and workqueue headers.

## Integration Points
Embedded in `struct xe_guc`. Used by the relay implementation, GuC CT inbound dispatch, and SR-IOV workqueue processing.

## Risks
All list and RID state depends on correct locking. The mempool size is initialized from SR-IOV mode and total VF count; too small a pool can cause relay allocation failures under bursty traffic. Diagnostics must be ratelimited to avoid log flooding.

## Test/Build Signals
Compile-time type availability is basic validation. Relay KUnit tests and SR-IOV runtime communication validate list, worker, and mempool behavior.
