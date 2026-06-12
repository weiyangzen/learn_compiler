# Research: sources/linux/fs/ocfs2/cluster/quorum.h

## Purpose
This header declares the OCFS2 quorum interface used by heartbeat and network code to report membership and connection changes.

## Important APIs and Data Structures
The header exports lifecycle functions `o2quo_init()` and `o2quo_exit()`, heartbeat event functions `o2quo_hb_up()`, `o2quo_hb_down()`, `o2quo_hb_still_up()`, network event functions `o2quo_conn_up()` and `o2quo_conn_err()`, and disk-timeout fencing hook `o2quo_disk_timeout()`.

## Control Flow
Callers report node state transitions into quorum as they occur. Quorum implementation aggregates the heartbeat and network views and defers fencing decisions until transitional holds clear.

## Dependencies
The header uses `u8` node identifiers and depends on the implementation in `quorum.c`. It is included by heartbeat and network cluster components.

## Integration Points
`heartbeat.c` invokes the disk-timeout hook and heartbeat membership hooks. `tcp.c` uses connection hooks to tell quorum when peers connect, fail, or remain heartbeating after connection loss.

## Risks
Call ordering matters: callers must pair up/down and connection/error events consistently or quorum counters and bitmaps can diverge. Because the implementation can fence the local node, event misuse has severe consequences.

## Test and Build Signals
Build signals include successful compilation of heartbeat and network users. Runtime signals include quorum init before event delivery, work flushed on exit, and correct fencing/no-fencing behavior when these hooks are exercised by cluster membership changes.
