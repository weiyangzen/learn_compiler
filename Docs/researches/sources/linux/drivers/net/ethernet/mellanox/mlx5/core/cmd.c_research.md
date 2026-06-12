# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/cmd.c

## Purpose

This file implements the mlx5 firmware command interface. It builds command descriptors and mailbox chains, manages command queue slots, rings the firmware doorbell, waits for completions via polling or EQ events, verifies signatures, maps delivery and firmware status to Linux errors, supports asynchronous callbacks, exposes debugfs command injection files, and initializes/enables/disables the command queue.

## Important APIs and Data Structures

- Public execution APIs: `mlx5_cmd_do()`, `mlx5_cmd_exec()`, `mlx5_cmd_exec_polling()`, and `mlx5_cmd_exec_cb()`.
- Async context APIs: `mlx5_cmd_init_async_ctx()` and `mlx5_cmd_cleanup_async_ctx()`.
- Mode/lifecycle APIs: `mlx5_cmd_init()`, `mlx5_cmd_cleanup()`, `mlx5_cmd_enable()`, `mlx5_cmd_disable()`, `mlx5_cmd_use_events()`, `mlx5_cmd_use_polling()`, `mlx5_cmd_flush()`, and `mlx5_cmd_set_state()`.
- Privileged UID APIs: `mlx5_cmd_add_privileged_uid()` and `mlx5_cmd_remove_privileged_uid()`.
- Object helper APIs: `mlx5_cmd_allow_other_vhca_access()`, `mlx5_cmd_alias_obj_create()`, and `mlx5_cmd_alias_obj_destroy()`.
- `struct mlx5_cmd_work_ent`: per-command work entry holding input/output messages, callback context, command index, token, state bits, timestamps, status, and completion objects.
- `struct mlx5_cmd_msg` and `struct mlx5_cmd_mailbox`: command input/output buffer representation, including the inline first block and linked DMA mailbox blocks.
- Command slots and throttling are controlled by semaphores in `cmd->vars`, a bitmask, `ent_arr`, token allocation, and per-opcode statistics.

## Control Flow

Synchronous callers enter through `mlx5_cmd_do()` or `mlx5_cmd_exec()`. `mlx5_cmd_exec()` uses `mlx5_cmd_do()` and then normalizes firmware outbox status through `mlx5_cmd_check()`. `mlx5_cmd_exec_polling()` forces polling, which is used when EQ completion is unavailable.

`cmd_exec()` rejects commands if the interface is down or an opcode is disallowed, applies throttling or unprivileged UID semaphores, allocates cached or fresh input/output command messages, copies caller buffers into mailbox chains, allocates a token, and invokes `mlx5_cmd_invoke()`.

`mlx5_cmd_invoke()` allocates a work entry, initializes completion state, queues work on the command workqueue, or handles page-management commands directly. Blocking callers wait in `wait_func()`. Async callers return once queued, and completion later invokes `mlx5_cmd_exec_cb_handler()`.

`cmd_work_handler()` waits for a command slot, installs the entry in `ent_arr`, fills the hardware command descriptor, sets signatures, records a timestamp, marks the entry pending, checks command availability, rings `dev->iseg->cmd_dbell`, and either polls or waits for an event completion path.

Event mode registers `cmd_comp_notifier()`, which calls `mlx5_cmd_comp_handler()` with the firmware completion vector. The completion handler copies the inline output, verifies signatures if enabled, records status, updates stats, releases command resources, and either completes a synchronous waiter or calls the async callback. Timeout recovery tries EQ recovery before forcibly completing an entry.

Enablement validates command interface revision, reads firmware command queue size/stride from the initialization segment, creates semaphores and DMA pools, allocates an aligned command descriptor page, writes the command queue DMA address to firmware-visible registers, creates message caches, and creates debugfs files. Disablement flushes work, removes debugfs files, destroys caches, frees DMA resources, and destroys UID tracking.

## Dependencies

The file depends on PCI state, DMA pools and coherent DMA, workqueues, semaphores, xarrays, completions, debugfs, notifier integration with mlx5 EQs, mlx5 timeout helpers, tracepoints, and the mlx5 interface segment registers. It includes `mlx5_core.h`, `lib/eq.h`, `lib/tout.h`, and `diag/cmd_tracepoint.h`.

It uses firmware command layout macros (`MLX5_GET`, `MLX5_SET`, `MLX5_ST_SZ_DW`, `MLX5_ADDR_OF`) and a large opcode-to-string/status mapping table for diagnostics.

## Integration Points

Almost every mlx5 subsystem that communicates with firmware depends on this file. The adjacent Makefile includes `cmd.o` in the base `mlx5_core-y` object list. CQ creation in `cq.c`, allocation helpers in other modules, devlink operations, steering, queue setup, health recovery, page management, and offloads all route firmware operations through these command APIs.

Completion delivery integrates with the EQ notifier path through `mlx5_cmd_use_events()` and can switch back to polling with `mlx5_cmd_use_polling()`. Debugfs integration creates a `cmd` directory under the device debugfs root with `in`, `out`, `out_len`, `status`, and `run` files.

## Risks

The command path is concurrency-sensitive. Command entries are referenced by worker, timeout, completion, and waiter paths; incorrect `cmd_ent_get()` or `cmd_ent_put()` handling can leak command slots or free entries while a late completion arrives. Timeout paths explicitly warn that command resources can leak after unrecovered timeouts.

Mailbox signatures, token matching, descriptor ownership, and memory barriers are hardware contract points. Removing or reordering barriers around descriptor writes and doorbells can break firmware communication. The all-slots-stalled guard prevents system-wide blocking but can cause transient `-EAGAIN` under severe firmware issues.

Throttling and privileged UID semaphores must be released on every error path. Debugfs command injection accepts raw user-provided command buffers, so it depends on debugfs permissions and developer-only usage assumptions.

## Test and Build Signals

Build signals include successful compilation of `cmd.o` in `mlx5_core-y`, tracepoint generation from `CREATE_TRACE_POINTS`, and no missing opcode/status definitions. Runtime signals include basic command execution during device probe, event-mode and polling-mode commands, async callback completion and cleanup, timeout recovery, command flush during teardown, debugfs command round trips, and error mapping for firmware outbox statuses.

Stress tests should cover many simultaneous commands, throttled opcodes, page-management queue commands, privileged and unprivileged UIDs, internal-error state, PCI channel offline state, and late completions after forced timeout.
