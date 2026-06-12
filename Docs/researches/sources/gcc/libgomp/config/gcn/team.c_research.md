# Research: sources/gcc/libgomp/config/gcn/team.c

## Purpose
This file manages AMD GCN team and worker-thread lifecycle, from kernel entry through per-team pool setup, worker idle looping, and team launch.

## Important APIs/Data Structures
The main entry points are `gomp_gcn_enter_kernel`, `gomp_gcn_exit_kernel`, `gomp_team_start`, and the private worker loop `gomp_thread_start`. Important structures are `struct gomp_thread`, `struct gomp_thread_pool`, `struct gomp_team`, `struct gomp_task`, and the GCN kernargs/arena/LDS state defined in `libgomp-gcn.h`.

## Control Flow
At kernel entry, lane 0 of each team initializes global ICV defaults, LDS arena pointers, the low-latency heap, per-thread descriptors, and a fixed thread pool; other lanes wait at `s_barrier` and then drop into the permanent worker loop. `gomp_thread_start` repeatedly docks on a simple barrier, executes assigned work when `thr->fn` is set, then participates in the final team barrier and task cleanup. `gomp_team_start` initializes the master thread's team/task state and publishes function/data/task state to the already-running worker threads before releasing them through the docking barrier.

## Dependencies
It depends on `libgomp.h`, `hsa.h`, the low-latency allocator instantiated in `allocator.c`, `build_indirect_map` from `target-indirect.c`, simple barriers, semaphores, and generic `../../team.c`.

## Integration Points
This is the core of GCN OpenMP execution: kernel prologues call into it, low-latency memory and team arenas are prepared here, and generic team logic is layered on top through the included `../../team.c`.

## Risks
The design assumes prestarted workers never exit and that the team master remains responsive; if it does not, workers eventually abort. ABI agreement on LDS offsets, arena sizing, and kernarg layout is also critical.

## Test/Build Signals
Signals include successful kernel entry/exit, correct worker release and docking behavior, functioning low-latency heap initialization, and proper cleanup of team-local thread state after target regions complete.
