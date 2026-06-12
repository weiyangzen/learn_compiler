# Research: sources/gcc/libgfortran/caf/shmem/teams_mgmt.c

## Purpose
`teams_mgmt.c` maintains team health metadata for the SHMEM backend. It updates per-team active-image counts after failures or normal image termination and reports standard-conforming health errors.

## Important APIs/data structures
- Globals `caf_current_team`, `caf_initial_team`, `caf_teams_formed`
- `update_teams_images`
- `check_health`

## Control flow
`update_teams_images` locks the team’s barrier mutex, compares the team’s cached terminated-image count against the supervisor-wide failed/finished totals, recounts currently `IMAGE_OK` members in the team map, updates `num_term_images`, and adjusts the team barrier count via `counter_barrier_add_locked`. `check_health` then converts global termination state into either `CAF_STAT_STOPPED_IMAGE`, `CAF_STAT_FAILED_IMAGE`, or success, using `caf_internal_error` for message formatting when the caller provides `STAT=`/`ERRMSG=`.

## Dependencies
- `teams_mgmt.h`
- `caf_error.h`
- Shared supervisor state and counter barriers

## Integration points
`shmem.c` invokes the `CHECK_TEAM_INTEGRITY` and `HEALTH_CHECK` macros from the header before synchronization and other operations that require all relevant images to be healthy.

## Risks
- The file updates counts but does not rebuild the team map; it relies on status filtering plus barrier-count adjustment.
- Because the decision is based on global counters, races in status propagation would affect many operations.

## Test/build signals
- Failed/stopped-image tests are the direct validation path.
- Team sync after image failure is particularly important because it exercises both count recomputation and health reporting.
