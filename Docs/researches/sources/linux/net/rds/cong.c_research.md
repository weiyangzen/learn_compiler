# Research: sources/linux/net/rds/cong.c

## Purpose
Implements RDS receive-side congestion tracking. It maintains per-local-address port bitmaps, queues congestion map updates to connections, wakes waiters and pollers, and supports socket-level congestion monitoring.

## Important APIs/Data Structures
- `struct rds_cong_map` is keyed by address in an rb-tree and contains bitmap pages, a waitqueue, and connection list.
- `rds_cong_from_addr()` allocates or finds the single map for an address.
- `rds_cong_get_maps()` attaches local and foreign maps to a connection.
- `rds_cong_set_bit()`, `rds_cong_clear_bit()`, and `rds_cong_wait()` manipulate and wait on per-port congestion bits.
- `rds_cong_queue_updates()` schedules affected connections to transmit updated maps.
- `rds_cong_map_updated()` handles received map changes and wakes sockets.

## Control Flow
Connection setup obtains congestion maps for both local and foreign addresses, allocating zeroed bitmap pages if necessary, then adds the connection to the local map list. When receive-buffer pressure changes, callers set or clear a port bit and queue map updates. Queueing marks each connection map as pending and schedules the send worker rather than transmitting inline under congestion locks.

Senders call `rds_cong_wait()` before sending to a congested port. Nonblocking sends either record monitor interest and return `-ENOBUFS`, or succeed if a concurrent update cleared the bit. Blocking sends sleep on the map waitqueue until the bit clears. Received congestion updates increment a global generation, wake map waiters and global poll waiters, and notify sockets registered for congestion monitoring.

## Dependencies
Depends on rbtrees, bitmap operations, waitqueues, spin/rw locks, RDS connection send workers, RDS stats, and message page mapping helpers.

## Integration Points
Connections call add/remove/get map helpers from `connection.c`. AF_RDS poll reads `rds_cong_updated_since()`. Socket options in `af_rds.c` add/remove sockets from congestion monitoring. `rds_cong_update_alloc()` creates congestion bitmap messages for send paths.

## Risks
`rds_cong_lock` is global and can be used from interrupt context, so update paths must not block. Map lifetime is module-wide and freed only at exit. Monitor notifications use a 64-bit mask assembled under socket lock, limiting direct notification granularity. Inline transport sends are explicitly avoided to prevent TCP socket-lock deadlocks.

## Test/Build Signals
Build requires RDS core message and stats helpers. Runtime signals include map allocation reuse, connection add/remove, port set/clear, blocking and nonblocking congestion wait, poll generation updates, monitor socket notification, congestion update message allocation, and module exit freeing all bitmap pages.
