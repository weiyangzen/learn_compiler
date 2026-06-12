# Research: sources/gcc/libgomp/config/nvptx/teams.c

## Purpose
Defines small NVPTX-specific `teams` entry points and team-number queries.

## Important APIs/Data Structures
- `GOMP_teams_reg` is a no-op placeholder.
- `omp_get_num_teams()` returns `gomp_num_teams_var + 1`.
- `omp_get_team_num()` returns shared variable `__gomp_team_num`.

## Control Flow
- `GOMP_teams_reg` ignores all parameters.
- The query functions are direct getters over libgomp global/shared state.

## Dependencies
- Includes `libgomp.h`.
- Depends on shared variable `__gomp_team_num` managed by `team.c` and `target.c`.

## Integration Points
- Supplies device-visible OpenMP `teams` query APIs that pair with `GOMP_teams4` in `target.c`.

## Risks
- The no-op `GOMP_teams_reg` suggests that registration logic happens elsewhere or is unnecessary on NVPTX; future assumptions about side effects here would be wrong.
- Correctness of `omp_get_team_num` depends on `__gomp_team_num` being updated for virtualized teams.

## Test/Build Signals
- Build signal is straightforward API compilation.
- Runtime signal is correct values from `omp_get_num_teams` and `omp_get_team_num` inside offloaded `teams` regions.
