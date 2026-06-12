# Research: sources/linux/block/blk-mq-debugfs.h

## Purpose
This header declares the internal blk-mq debugfs interface and hides configuration-dependent stubs. It allows the rest of the block layer to register or unregister debugfs state without carrying local `#ifdef CONFIG_BLK_DEBUG_FS` logic.

## Important APIs/Data Structures
The key type is `struct blk_mq_debugfs_attr`, which describes a debugfs file by name, permissions, show/write callbacks, and optional `seq_operations`. The header declares request-formatting helpers and registration functions for queues, hctxs, schedulers, scheduler hctx files, and rq_qos directories. It also exposes `queue_zone_wplugs_show()` when both zoned support and blk debugfs are enabled, with a stubbed zero-returning version otherwise.

## Control Flow
There is no substantive runtime flow in the header itself. With `CONFIG_BLK_DEBUG_FS`, callers reach the real implementations in `blk-mq-debugfs.c`. Without it, all registration helpers become empty inline stubs, so debug instrumentation calls compile away.

## Dependencies
The header depends on `CONFIG_BLK_DEBUG_FS`, `seq_file` declarations, and matching implementation functions. It forward-declares `struct blk_mq_hw_ctx` and relies on external block-layer definitions for `struct request_queue` and `struct request`.

## Integration Points
This file is included by blk-mq core, schedulers, and rq_qos code that want to surface internal state in debugfs. Its main integration value is the stable attribute descriptor contract used by scheduler and rq_qos code to publish their own debugfs entries through common registration code.

## Risks
As with most configuration-gated headers, the primary risk is mismatch between the declarations and the implementation or the disabled stubs. Because the stubbed functions silently do nothing, missing debugfs output can be a configuration issue rather than a runtime bug, which matters during debugging.

## Test/Build Signals
Build signals are successful inclusion from both debug-enabled and debug-disabled configurations, with no unresolved symbols and correct inlining of the stubs. Runtime signals are indirect: debugfs registration calls should either create files when enabled or safely vanish when disabled.
