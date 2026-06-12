# Research: sources/linux/block/mq-deadline.c

## Purpose
This file implements the `mq-deadline` blk-mq scheduler, a multi-queue adaptation of the classic deadline scheduler. It balances throughput and fairness by maintaining sorted and FIFO-ordered request sets, expiring old requests, separating priorities, and limiting how long reads can starve writes.

## Important APIs/Data Structures
- `struct deadline_data` owns the scheduler-wide dispatch list, per-priority request state, batching counters, starvation counters, and tunable parameters.
- `struct dd_per_prio` contains RB trees sorted by sector, FIFO lists by direction, last dispatched positions, and simple accounting counters.
- Priority classes map from request I/O priority class to scheduler buckets through `ioprio_class_to_prio[]`.
- Core hooks are registered in `elevator_type mq_deadline`, including merge, insert, dispatch, finish, and sysfs/debugfs interfaces.
- Tunables include `read_expire`, `write_expire`, `prio_aging_expire`, `writes_starved`, `fifo_batch`, and `front_merges`.

## Control Flow
- `dd_init_sched()` allocates scheduler state, initializes per-priority FIFO and RB trees, sets defaults, and marks the queue as single-queue scheduled from the scheduler's perspective.
- Inserted requests go through merge checks first; non-merged requests are placed on both a sector-sorted RB tree and an expiry-ordered FIFO list.
- Dispatch first drains the explicit `dispatch` list, then checks aged lower-priority requests, then walks priorities from RT to idle.
- Within one priority bucket, `__dd_dispatch_request()` either continues a batch near the last position or switches direction based on expiry and starvation rules.
- Completion only bumps accounting counters because requests may have bypassed the scheduler entirely.

## Dependencies
- Depends on blk-mq scheduler infrastructure, RB-tree helpers, request hashing and merge helpers, request I/O priority encoding, and optional debugfs exposure.
- Uses local elevator and blk headers for queue operations and request inspection.

## Integration Points
- Registered as `"mq-deadline"` with alias `"deadline"`, making it selectable as a queue scheduler for blk-mq devices.
- Consumes task/request I/O priority produced upstream by `ioprio.c` and blk core request metadata.
- Exposes runtime tunables through scheduler sysfs files and queue state through debugfs.

## Risks
- The scheduler uses one shared lock for queue-wide state, so lock contention or incorrect list/RB-tree updates can corrupt ordering or starve traffic.
- Request accounting intentionally tolerates bypassed requests; misinterpreting the stats can make debugging harder.
- Starvation and expiry tuning directly affect latency and fairness, so regressions are often behavioral rather than outright crashes.

## Test/Build Signals
- Important runtime tests are read-heavy versus write-heavy mixes, request-priority differentiation, front-merge behavior, dispatch ordering near sector locality, and sysfs tuning updates.
- Build success depends on blk-mq scheduler callback signatures and optional debugfs helpers remaining compatible.
