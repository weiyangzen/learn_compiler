# Research: sources/gcc/libgomp/config/gcn/teams.c

## Purpose
This file provides AMD GCN implementations of the OpenMP teams API surface used inside device code.

## Important APIs/Data Structures
The relevant symbols are `GOMP_teams_reg`, `omp_get_num_teams`, and `omp_get_team_num`. `omp_get_team_num` reads the LDS location identified by `GOMP_TEAM_NUM`.

## Control Flow
`GOMP_teams_reg` is a stub that ignores its arguments on this target. `omp_get_num_teams` returns `gomp_num_teams_var + 1`, and `omp_get_team_num` reads the current team id from LDS state initialized by `target.c` or `team.c`.

## Dependencies
It depends on `libgomp.h`, the global `gomp_num_teams_var`, and the ABI constant `GOMP_TEAM_NUM`.

## Integration Points
Compiler-generated device code uses these entry points for OpenMP teams queries. The values are maintained by `GOMP_teams4` in `target.c`.

## Risks
Because `GOMP_teams_reg` is a stub, any caller expecting richer registration semantics will not get them. Correctness of the query APIs also depends on LDS team-number state being initialized consistently.

## Test/Build Signals
Signals include correct team-number reporting inside device teams regions and successful exported aliases for the OpenMP query functions.
