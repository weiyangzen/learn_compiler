# Research: sources/gcc/libgomp/barrier.c

## Purpose
This file exposes the public `GOMP_barrier` and `GOMP_barrier_cancel` entry points and delegates the actual synchronization to the team-specific barrier backend.

## Important APIs/Data Structures
The two exported functions operate on the current `struct gomp_thread`, its `struct gomp_team`, and the embedded `team->barrier`.

## Control Flow
`GOMP_barrier` fetches the current thread and team and returns immediately for orphaned barriers, which OpenMP permits. Otherwise it forwards to `gomp_team_barrier_wait`; the cancellable variant forwards to `gomp_team_barrier_wait_cancel` and returns its boolean result.

## Dependencies
It depends on `gomp_thread()` and the target-specific barrier implementation selected by the active platform headers and source files.

## Integration Points
This file is a thin API layer above `config/linux/bar.c`, `config/gcn/bar.c`, or other target backends. It is the point where compiler-emitted barrier calls enter the runtime.

## Risks
Behavioral correctness is almost entirely inherited from the backend barrier implementation. The notable local assumption is that cancellable barriers should never be orphaned, as documented in the comment.

## Test/Build Signals
Signals include correct no-op handling for orphaned barriers and correct forwarding into team barrier and cancellation logic on real parallel teams.
