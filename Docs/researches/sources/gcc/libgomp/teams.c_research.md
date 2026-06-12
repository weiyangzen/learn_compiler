# Research: sources/gcc/libgomp/teams.c

## Purpose
Implements the host-side OpenMP `teams` construct and the basic query APIs for team count and team number. It is much smaller than `team.c` because it orchestrates repeated execution rather than low-level worker creation.

## Important APIs / Data Structures
The main runtime entry point is `GOMP_teams_reg`, with query helpers `omp_get_num_teams` and `omp_get_team_num`. It uses `struct gomp_thread` and the thread-local ICV returned by `gomp_icv(true)` to save and restore `thread_limit_var`.

## Control Flow
`GOMP_teams_reg` resolves `thread_limit` from the clause or runtime variable, temporarily overrides the current ICV, computes a default team count when the caller requested zero, then iterates `team_num` from zero to `num_teams - 1` and calls the outlined region function each time. The function restores both thread-local counters and the previous thread-limit value before returning.

## Dependencies
The file includes `libgomp.h` and `limits.h`, and it depends on thread-local runtime state established by `team.c`. It also uses global knobs such as `gomp_teams_thread_limit_var` and `gomp_nteams_var`.

## Integration Points
Compiler-lowered host `teams` constructs call `GOMP_teams_reg`, while user code can observe the state through `omp_get_num_teams` and `omp_get_team_num`. Tests that combine `teams` with `parallel` or allocation clauses, such as `allocate-1.c` and `allocate-3.c`, rely on this machinery.

## Risks
The default `num_teams` fallback of `3` is a policy choice that can surprise readers if they expect one team without an explicit clause. Because the implementation mutates thread-local ICV state around callbacks, incorrect save/restore behavior would leak `thread_limit` changes into surrounding regions.

## Test / Build Signals
No inline test directives are present. In this subset, `allocate-1.c` and `allocate-3.c` both contain `#pragma omp teams` regions that indirectly validate the state exported by this file.
