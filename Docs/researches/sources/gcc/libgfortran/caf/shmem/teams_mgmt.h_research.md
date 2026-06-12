# Research: sources/gcc/libgfortran/caf/shmem/teams_mgmt.h

## Purpose
`teams_mgmt.h` defines the in-memory representation of SHMEM teams and the macros/helpers used to keep team state consistent as images fail, stop, or change active team context.

## Important APIs/data structures
- `struct caf_shmem_team` with:
  - parent pointer
  - team number
  - image index within the team
  - saved parent-team memid state
  - list of allocated coarrays owned by the team
  - shared `shmem_image_info` containing barrier, collective state, team ids, active-map size, terminated-image count, last memid, and image map
- Global team pointers: `caf_current_team`, `caf_initial_team`, `caf_teams_formed`
- Helper macros `CHECK_TEAM_INTEGRITY` and `HEALTH_CHECK`
- Functions `update_teams_images` and `check_health`

## Control flow
The header exposes a stack/tree model for teams: active team, parent chain, and a side list of formed-but-not-active teams. The macros are designed to be cheap call-site guards around operations that require accurate team membership and health state.

## Dependencies
- `alloc.h`, `collective_subroutine.h`, `supervisor.h`

## Integration points
This header is heavily consumed by `shmem.c`, `supervisor.c`, `sync.c`, and `thread_support.c`. Team metadata also embeds collective and barrier substructures, so it is a composition point for several modules.

## Risks
- The team struct mixes purely local bookkeeping with shared-memory-backed metadata, which is easy to misread.
- Team memid management is part of allocation identity; changes here affect coarray namespace isolation across teams.

## Test/build signals
- FORM TEAM / CHANGE TEAM / END TEAM tests validate the model.
- Failed-image tests confirm that `CHECK_TEAM_INTEGRITY` keeps counts in sync with supervisor state.
