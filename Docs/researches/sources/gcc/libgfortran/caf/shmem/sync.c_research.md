# Research: sources/gcc/libgfortran/caf/shmem/sync.c

## Purpose
`sync.c` implements the SHMEM backend’s synchronization mechanisms beyond the generic counter barrier. It covers `SYNC IMAGES` rendezvous via a shared matrix, whole-team barriers, and shared event waiting/signaling primitives.

## Important APIs/data structures
- `sync_init`, `sync_init_supervisor`
- `sync_all`, `sync_team`
- `sync_table`
- `lock_event`, `unlock_event`, `event_post`, `event_wait`
- Internal table lock helpers

## Control flow
Supervisor initialization allocates an `N x N` integer table plus one condition variable per image. `sync_table` uses the table as a directed progress matrix: when image `j` syncs with image `i`, it increments entry `(i,j)` and waits until the symmetric counter reflects the peer’s matching call. If `size == 0`, the function treats the target set as the active team’s full mapped image set while skipping images already marked non-OK. `sync_all` and `sync_team` reduce to `counter_barrier_wait`.

## Dependencies
- `supervisor.h`, `sync.h`, `teams_mgmt.h`, `thread_support.h`
- Shared-memory allocation via `alloc_get_allocator`

## Integration points
`shmem.c` routes `SYNC ALL`, `SYNC IMAGES`, events, and some lock-related behavior through this module. The supervisor also signals the condition variables when images fail or exit.

## Risks
- The `sync_table` matrix is subtle and depends on consistent real-image indexing after team remapping.
- Failed-image handling is mixed into the wait logic; stale status propagation could deadlock peers.
- Event signaling uses one shared condition variable, so ordering semantics are intentionally simple.

## Test/build signals
- Subset `SYNC IMAGES` tests are the primary validation path.
- Failed-image scenarios are important because they exercise the wakeup-on-supervisor-change logic.
