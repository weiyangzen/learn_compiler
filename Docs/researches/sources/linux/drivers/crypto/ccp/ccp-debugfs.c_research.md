# Research: sources/linux/drivers/crypto/ccp/ccp-debugfs.c

## Purpose
This file exposes runtime CCP device and queue internals through debugfs. It provides human-readable summaries of engine presence, queue counts, interrupt totals, and per-queue operation counters, plus write hooks to reset collected statistics.

## Important APIs/Data Structures
- Read paths: `ccp5_debugfs_info_read`, `ccp5_debugfs_stats_read`, `ccp5_debugfs_queue_read`.
- Write paths: `ccp5_debugfs_stats_write`, `ccp5_debugfs_queue_write`.
- Helper: `ccp5_debugfs_reset_queue_stats`.
- Setup/teardown: `ccp5_debugfs_setup`, `ccp5_debugfs_destroy`.
- File operations: `ccp_debugfs_info_ops`, `ccp_debugfs_queue_ops`, `ccp_debugfs_stats_ops`.

## Control Flow
`ccp5_debugfs_setup` creates a top-level `ccp` directory if needed, creates a per-device directory named after `ccp->name`, then adds `info` and `stats` files plus one `qN/stats` entry per queue. `ccp5_debugfs_destroy` recursively removes the shared top-level tree.

The read methods build small temporary buffers with formatted text. `info` reports device name, RNG name, queue counts, hardware version, engine bits, and LSB information by decoding `CMD5_PSP_CCP_VERSION`. `stats` aggregates interrupt and operation totals across queues. Per-queue reads display queue-local counters and enabled interrupt classes.

The write methods reset counters only; they ignore user payload content and treat any write as a reset request.

## Dependencies
- Linux debugfs API and CCP register definitions from `ccp-dev.h`.
- Intended for version 5 style devices and their queue statistics.

## Integration Points
- Called from `ccp-dev-v5.c` under `CONFIG_CRYPTO_DEV_CCP_DEBUGFS`.
- Reads live fields from `struct ccp_device` and `struct ccp_cmd_queue`, so it reflects whatever the device back end updates.

## Risks
- The stats output contains a likely labeling bug: the line for `total_3des_ops` is printed with the label `SHA`, duplicating the actual SHA line.
- Debugfs teardown is global rather than per-device only, so destroy sequencing across multiple devices matters.
- The read buffers are fixed-size; while current output is small, future field growth could truncate silently.

## Test/Build Signals
- Build signal: compiled only when `CONFIG_CRYPTO_DEV_CCP_DEBUGFS` is enabled.
- Runtime signals: presence of `/sys/kernel/debug/ccp/...` entries and readable text for device/queue stats.
- Validation should include counter resets via writes and multi-device setup/teardown behavior.
