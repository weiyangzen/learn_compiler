# Research: sources/icecream/scheduler/job.cpp

## Purpose
This file implements the scheduler’s lightweight `Job` record: the scheduler-side representation of a compile request as it moves from queueing to assignment to completion.

## Important APIs/Data Structures
- `Job::Job(unsigned int, CompileServer*)`: initializes a new job and increments the submitter’s submitted-job count.
- `Job::~Job()`: decrements the submitter’s submitted-job count.
- Accessors/mutators for:
  - IDs: `id`, `localClientId`
  - lifecycle: `state`, `startTime`, `startOnScheduler`, `doneTime`
  - routing: `server`, `submitter`
  - environment/target data: `environments`, `targetPlatform`
  - metadata: `fileName`, `argFlags`, `language`, `preferredHost`
  - compatibility requirements: `minimalHostVersion`, `requiredFeatures`
  - priority: `niceness`
  - grouping: `masterJobFor`

## Control Flow
1. `scheduler.cpp` creates a `Job` when a daemon submits `GET_CS`.
2. The constructor stores the submitter pointer, initializes state to `PENDING`, and increments that submitter’s `submittedJobsCount`.
3. Scheduler logic fills in environment, language, target, niceness, and feature requirements using the simple setters.
4. Once assigned, the scheduler updates `server`, `state`, and timing fields.
5. On completion or cleanup, deletion of the `Job` automatically decrements the submitter’s submitted-job count.

## Dependencies
- Depends on the `CompileServer` interface for submitter/server pointers and submitted-job accounting.
- Uses `Environments` from the shared protocol layer via `job.h`.

## Integration Points
- `scheduler.cpp` owns the lifecycle of `Job` instances inside the global `jobs` map and pending-request queues.
- `compileserver.cpp` reads job attributes to evaluate host eligibility.
- `masterJobFor()` supports grouped requests from one `GET_CS` message when multiple slots are requested together.

## Risks
- The object is intentionally passive; invariants such as state transitions and pointer validity are enforced externally in `scheduler.cpp`.
- The destructor always decrements the original submitter counter. If submitter ownership semantics ever changed, that hidden side effect would become a trap.
- `masterJobFor` stores raw pointers, so grouped-job cleanup relies on the scheduler deleting related jobs in a safe order.

## Test/Build Signals
- Build signal is simple because this file is mostly straightforward field plumbing.
- Runtime correctness is visible in queue accounting, submitter overload heuristics, preferred-host handling, and feature/version gating across the scheduler.
