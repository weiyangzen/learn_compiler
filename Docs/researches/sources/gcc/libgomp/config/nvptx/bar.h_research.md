# Research: sources/gcc/libgomp/config/nvptx/bar.h

## Purpose
Defines the NVPTX barrier data structure and most barrier-state transitions inline, leaving only hardware synchronization and task handling to `bar.c`.

## Important APIs/Data Structures
- `gomp_barrier_t` contains `total`, `generation`, `awaited`, and `awaited_final`.
- `gomp_barrier_state_t` is `unsigned int`.
- Flag layout: `BAR_TASK_PENDING`, `BAR_WAS_LAST`, `BAR_WAITING_FOR_TASK`, `BAR_CANCELLED`, `BAR_INCR`.
- Inline helpers cover init, reinit, wait-start, final-wait-start, task-pending flags, completion tests, and `gomp_team_barrier_done`.

## Control Flow
- `gomp_barrier_wait_start` and `gomp_barrier_wait_final_start` snapshot generation, decrement an awaited counter with `MEMMODEL_ACQ_REL`, and mark the last thread.
- `gomp_team_barrier_wake` is a no-op because NVPTX threads block in hardware barriers rather than sleeping on a queue.
- Completion checks compare generation values with wraparound-aware arithmetic.

## Dependencies
- Includes `mutex.h` and relies on libgomp memory-model macros.

## Integration Points
- Used by `bar.c`, `simple-bar.h`, and any NVPTX team-management code that needs barrier state inspection.

## Risks
- The generation field multiplexes flags and counter bits, so any new flag must preserve wraparound semantics.
- The no-op wake path is only valid because waiting is implemented entirely through CTA barrier instructions.

## Test/Build Signals
- Build signal is successful inlining into NVPTX compilation units.
- Runtime signal is correct barrier completion across repeated generations and task phases.
