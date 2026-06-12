# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/cq.c

## Purpose

This file implements mlx5 core completion queue management. It creates and destroys firmware CQs, registers them with completion and async EQ lookup trees, dispatches completion callbacks through a bounded tasklet mechanism, queries and modifies CQs, and provides a helper for moderation changes.

## Important APIs and Data Structures

- `mlx5_create_cq()`: low-level CQ creation that submits `CREATE_CQ`, initializes `struct mlx5_core_cq`, registers it with EQs, and adds debugfs state.
- `mlx5_core_create_cq()`: wrapper around `mlx5_create_cq()` that normalizes command status through `mlx5_cmd_check()`.
- `mlx5_core_destroy_cq()`: removes debug/EQ registration, sends `DESTROY_CQ`, synchronizes IRQs, drops the CQ reference, and waits for free completion.
- `mlx5_core_query_cq()`: sends `QUERY_CQ`.
- `mlx5_core_modify_cq()`: sends `MODIFY_CQ`.
- `mlx5_core_modify_cq_moderation()`: builds a modify command for CQ period and max count.
- `mlx5_cq_tasklet_cb()` and `mlx5_add_cq_to_tasklet()`: completion callback batching through `struct mlx5_eq_tasklet`.
- `struct mlx5_core_cq`: referenced here for `cqn`, `cons_index`, `arm_sn`, `eq`, `uid`, `arm_db`, `refcount`, `free`, `comp`, `tasklet_ctx`, `pid`, and `irqn`.

## Control Flow

Completion events call `mlx5_add_cq_to_tasklet()`, which locks the EQ tasklet context, ensures the CQ is not already queued, takes a CQ reference, appends it to the tasklet list, and schedules the tasklet if needed. `mlx5_cq_tasklet_cb()` splices pending CQs to a processing list, invokes each CQ's completion callback, releases the CQ reference, and reschedules if processing exceeds the bounded time window or work remains.

CQ creation extracts the completion EQ number from the command input, maps it to an EQ with `mlx5_eqn2comp_eq()`, sends `CREATE_CQ` through `mlx5_cmd_do()`, initializes CQ software fields, sets the initial arm doorbell sequence when `arm_db` is present, installs a dummy callback if no completion callback was provided, and registers the CQ in both the completion EQ and async EQ trees. If async EQ registration fails, it unregisters from the completion EQ and destroys the firmware CQ.

CQ destruction removes debugfs state and EQ registrations first, then sends `DESTROY_CQ`. On success it synchronizes the IRQ associated with the completion EQ, drops the software reference with `mlx5_cq_put()`, and waits for the CQ's `free` completion.

Query and modify helpers build small command mailboxes and delegate to the command interface. The moderation helper sets period/count fields and modify field select bits before calling `mlx5_core_modify_cq()`.

## Dependencies

The file depends on mlx5 command APIs, EQ lookup and CQ registration helpers from `lib/eq.h`, tasklets, spinlocks, jiffies timing, IRQ synchronization, debug CQ helpers, and mlx5 command layout macros. It includes RDMA verbs and mlx5 CQ public headers because CQs are shared by mlx5 core consumers.

## Integration Points

`cq.o` is part of the base `mlx5_core-y` object list in the adjacent Makefile. Queue consumers use these APIs to create firmware CQs and receive completion callbacks. EQ code calls `mlx5_add_cq_to_tasklet()` when completion events arrive. Debug infrastructure is updated through `mlx5_debug_cq_add()` and `mlx5_debug_cq_remove()`.

The command path goes through `mlx5_cmd_do()`, `mlx5_cmd_check()`, `mlx5_cmd_exec_in()`, `mlx5_cmd_exec_inout()`, and `mlx5_cmd_exec()`.

## Risks

CQ lifetime is split across firmware state, EQ lookup trees, tasklet references, IRQ handlers, and caller-held references. Destroy must prevent new event lookup, wait for in-flight IRQ/tasklet use, and only then allow memory to be freed. The comments around possible future CQ migration note a race area: completions can still arrive on old EQs if migration is added.

The tasklet callback deliberately limits processing time to avoid monopolizing softirq context, so a high completion rate can cause repeated rescheduling. Callers must provide a valid `comp` callback or accept the dummy error callback. User CQs do not use `arm_db`, so the initialization behavior differs from kernel CQs.

## Test and Build Signals

Build signals include compiling `cq.o` as part of `mlx5_core-y` and successful linkage against EQ, command, and debug helpers. Runtime signals include CQ create/destroy cycles, completion callback delivery, duplicate event coalescing while a CQ is already queued, tasklet rescheduling under load, query/modify command success, moderation updates, and clean teardown with no late CQ event use-after-free.
