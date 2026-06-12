# Research: sources/linux/lib/dim/rdma_dim.c

## Purpose
This file implements Dynamic Interrupt Moderation decisions for RDMA completion queues. It adapts DIM profile indexes based on completions and completion-per-event ratios.

## Important APIs/Data Structures
The exported API is `void rdma_dim(struct dim *dim, u64 completions)`. Local helpers are `rdma_dim_step()`, `rdma_dim_stats_compare()`, and `rdma_dim_decision()`. The code uses `struct dim`, `struct dim_sample`, and `struct dim_stats`, especially completion rate `cpms`, completion-per-event ratio `cpe_ratio`, `profile_ix`, and tuning state.

## Control Flow
Each `rdma_dim()` call increments the measuring sample event counter and completion counter. In measurement state, it waits for `DIM_NEVENTS`, calculates stats, and asks `rdma_dim_decision()` whether the profile changed. A changed profile sets `DIM_APPLY_NEW_PROFILE` and schedules work; otherwise the function starts a new measurement window. The decision logic compares completion rate first and CPE ratio second, turns direction on worse stats, steps on better stats, and can reset to profile 0 when same stats have a low ratio relative to the profile index.

## Dependencies
The file depends on generic DIM declarations and helpers from `<linux/dim.h>` and `dim.c`, plus workqueue scheduling through `schedule_work()`.

## Integration Points
RDMA drivers feed completion counts into `rdma_dim()` and provide `dim->work` to apply changed moderation settings after the state reaches `DIM_APPLY_NEW_PROFILE`.

## Risks
The function assumes callers update it at a meaningful cadence. Completion counters and event counters must correspond to the same queue. The low-ratio reset heuristic can jump directly to profile 0, so drivers should validate profile ordering against hardware behavior.

## Test/Build Signals
Signals include DIM library builds, RDMA traffic simulations with improving, worsening, and flat completion rates, work scheduling on profile changes, and no scheduling when stats are unchanged.
