# Research: sources/gcc/libgomp/team.c

## Purpose
Manages libgomp thread teams, worker pools, nested-team startup, affinity placement, and teardown. It is the central host-runtime file for turning an OpenMP parallel region into a configured `gomp_team` plus worker threads.

## Important APIs / Data Structures
Important entry points include `gomp_new_team`, `gomp_team_start`, `gomp_team_end`, `gomp_free_thread`, `gomp_pause_host`, and `gomp_new_icv`. Core structures are `struct gomp_team`, `struct gomp_thread`, `struct gomp_thread_pool`, `struct gomp_thread_start_data`, and the per-task ICV data copied into implicit tasks.

## Control Flow
Team startup allocates or reuses a team object, snapshots the caller thread state, initializes the master implicit task, computes effective thread counts and binding policy, then either reuses parked workers or spawns new pthreads. Team shutdown reverses the state transition, frees or parks workers, drains work-share state, and tears down task or pool resources through constructor/destructor-managed TLS and pool cleanup helpers.

## Dependencies
The file depends on `libgomp.h`, `pool.h`, pthread support when `LIBGOMP_USE_PTHREADS` is enabled, libgomp semaphores and barriers, affinity/place metadata, and global runtime configuration such as `gomp_nthreads_var_list`, `gomp_bind_var_list`, and `gomp_places_list`.

## Integration Points
`team.c` feeds execution context to `task.c` by installing implicit tasks and team queues, and it is used by `teams.c` when a host `teams` region changes thread limits. Tests that enter parallel, teams, or nested constructs rely on this file even when they target higher-level semantics such as allocation or cancellation.

## Risks
The affinity and pool-reuse logic is dense and highly stateful, so regressions can show up as wrong binding, stale thread reuse, or mismatched barrier thresholds. Cleanup ordering is another risk area because TLS teardown, detached threads, implicit tasks, and cached last-team reuse all have to agree on ownership.

## Test / Build Signals
There are no per-file DejaGNU directives here. Runtime confidence instead comes indirectly from any tests in this subset that enter `parallel`, `teams`, nested parallelism, or task execution while relying on correct team sizing, worker wake-up, and teardown.
