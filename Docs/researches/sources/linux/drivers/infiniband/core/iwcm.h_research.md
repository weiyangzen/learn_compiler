# Research: sources/linux/drivers/infiniband/core/iwcm.h

## Purpose

`iwcm.h` defines the private state container and state/flag values used by the iWARP Connection Manager implementation in `iwcm.c`.

## Important APIs/Data Structures

- `enum iw_cm_state` defines the CM ID lifecycle: `IW_CM_STATE_IDLE`, `LISTEN`, `CONN_RECV`, `CONN_SENT`, `ESTABLISHED`, `CLOSING`, and `DESTROYING`.
- `struct iwcm_id_private` wraps the public `struct iw_cm_id` with implementation state, flags, associated `struct ib_qp`, completion, waitqueue, spinlock, refcount, and a free list of preallocated work entries.
- `IWCM_F_DROP_EVENTS` tells queued work to discard incoming events during destruction.
- `IWCM_F_CONNECT_WAIT` marks an active provider downcall such as connect or accept that destroy/disconnect paths must wait out.

## Control Flow

The header has no executable flow, but `iwcm.c` uses the state enum to validate every public operation and provider event. IDs are created in idle state, may become listeners or active connection attempts, transition to established through provider events, move through closing on disconnect, and finally become destroying during teardown. The waitqueue and flags coordinate state transitions that cross provider callbacks and workqueue event processing.

## Dependencies

The header depends on RDMA public iWARP CM and QP types through the source file that includes it, plus Linux completion, waitqueue, spinlock, refcount, and list primitives.

## Integration Points

- Included only by the iWARP CM implementation in this subset.
- The first member of `struct iwcm_id_private` is the public `struct iw_cm_id`, allowing `container_of()` conversion in exported API handlers and provider callback paths.
- `work_free_list` is consumed by `iwcm.c` to avoid event-time allocations in interrupt context.

## Risks

- State enum values are used in switch statements with `BUG()` on impossible transitions; adding states requires auditing every switch in `iwcm.c`.
- The private object embeds the public ID, so lifetime errors on public pointers directly affect the private state.
- The flags are numeric bit positions and must remain distinct.

## Test/Build Signals

- Build coverage comes from compiling `iwcm.c`.
- State-machine tests for `iwcm.c` are the meaningful validation for this header: listen, active connect, passive accept/reject, disconnect, close, and destroy paths should all exercise these fields.
