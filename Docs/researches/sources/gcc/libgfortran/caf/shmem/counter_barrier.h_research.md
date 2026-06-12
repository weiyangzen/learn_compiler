# Research: sources/gcc/libgfortran/caf/shmem/counter_barrier.h

## Purpose
`counter_barrier.h` declares a shared synchronization primitive that combines barrier semantics with a mutable counter.

## Important APIs/data structures
- `counter_barrier` fields:
  - `mutex`
  - `cond`
  - `wait_count`
  - `curr_wait_group`
  - `count`
- Public operations for initialization, waiting, increment/decrement, non-signaling count adjustment, and count queries.

## Control flow
The header documents two intended modes:
- Barrier mode: initialize with the number of images and wait until all participants arrive.
- Queue/counter mode: initialize with zero, then use add/wait operations to model available work or event counts.

## Dependencies
- `thread_support.h`

## Integration points
Included by synchronization, collectives, teams, and supervisor code. Because the struct lives in shared memory, layout stability is part of the ABI within the SHMEM backend.

## Risks
- Comments note that some operations are only safe when the mutex is already held; misuse can be subtle.
- The same primitive serving two modes improves reuse but increases conceptual load for maintainers.

## Test/build signals
- Any issue here tends to surface as deadlocks or missed wakeups across many different coarray features, making this header central to backend reliability.
