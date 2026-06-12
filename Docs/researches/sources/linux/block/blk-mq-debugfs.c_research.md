# Research: sources/linux/block/blk-mq-debugfs.c

## Purpose
This file exposes blk-mq internal state through debugfs. It creates queue-, hardware-context-, software-context-, scheduler-, and rq_qos-scoped debug entries that let developers inspect requests, tag bitmaps, queue flags, and dispatch state at runtime.

## Important APIs/Data Structures
The file defines the attribute descriptor `struct blk_mq_debugfs_attr`, file operations `blk_mq_debugfs_fops`, and several attribute tables such as `blk_mq_debugfs_queue_attrs[]`, `blk_mq_debugfs_hctx_attrs[]`, and `blk_mq_debugfs_ctx_attrs[]`. Public registration helpers include `blk_mq_debugfs_register()`, `blk_mq_debugfs_register_hctx()`, `blk_mq_debugfs_unregister_hctx()`, `blk_mq_debugfs_register_sched()`, `blk_mq_debugfs_unregister_sched()`, and `blk_mq_debugfs_register_rq_qos()`. `__blk_mq_debugfs_rq_show()` is the shared request formatter used across multiple seq files.

## Control Flow
Read-only attributes are served either through `single_open()` with a `.show` callback or `seq_open()` with a dedicated `seq_operations` table for request lists. `blk_mq_debugfs_register()` first creates queue-level files, then ensures each hardware queue has a debugfs directory with hctx- and ctx-level files, and finally registers per-rq_qos subdirectories. The writable `state` attribute parses commands like `run`, `start`, and `kick` and turns them into queue actions. Unregistration tears down recursive debugfs subtrees and clears stored dentry pointers.

## Dependencies
The implementation depends on `CONFIG_BLK_DEBUG_FS`, debugfs core APIs, seq_file iteration, blk-mq internal locks, request formatting helpers, scheduler headers, and rq_qos metadata. It also conditionally integrates zoned-device reporting through `queue_zone_wplugs_show()`.

## Integration Points
This code is the observability layer for blk-mq internals. It integrates with request queues, hardware contexts, software contexts, elevator-specific debug attributes, and rq_qos policies by using their native pointers as debugfs auxiliary data. The shared request printer is reused anywhere a list of `struct request` objects needs inspection.

## Risks
The file intentionally exposes concurrent internal state, so many readers operate under spinlocks or `elevator_lock`, but request state can still change while being printed. The writable `state` file guards against use-after-free on dying queues, yet it still provides direct operational hooks into dispatch behavior, so incorrect writes can perturb live queues. There is also a lot of conditional registration logic, which means dentry lifetime and null-pointer handling must stay consistent as queues, schedulers, or rq_qos policies come and go.

## Test/Build Signals
Build signals are successful compilation under `CONFIG_BLK_DEBUG_FS` and correct stubbing when disabled. Runtime signals include populated debugfs trees under each blk-mq queue, readable request dumps with operation and flag decoding, working `state` writes for `run` / `start` / `kick`, and proper cleanup of directories when queues or schedulers are unregistered.
