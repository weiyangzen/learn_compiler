# Research: sources/gcc/libgfortran/caf/shmem.c

## Purpose
`shmem.c` is the main shared-memory/process-image implementation of the GNU Fortran coarray runtime. It is the largest concrete `libcaf` backend in this subset and implements the operational semantics behind coarray allocation, remote access, synchronization, collectives, atomics, events, locks, random seeding, and team management.

## Important APIs/data structures
- Backend globals: `caf_static_list`, `next_memid`, accessor hash-table state.
- Accessor dispatch types `getter_t`, `is_present_t`, `receiver_t`, stored in `struct accessor_hash_t`.
- Major ABI entry points from `libcaf.h`, including registration, sync, remote get/put, collectives, atomics, locks/events, failed/stopped image queries, and team APIs.
- SHMEM token type `caf_shmem_token_t` from `supervisor.h`, which carries base pointer, descriptor, per-image size, allocation id, and ownership.

## Control flow
Initialization splits between supervisor and worker processes using environment markers from `shared_memory_get_env()` and the supervisor loop in `supervisor.c`. Registration handles several special registration classes: static coarrays, mapped views, lock/event storage, allocate-only buffers, and team-tracked allocations. Synchronization routes to `sync_all`, `sync_table`, or team barriers after health checks. Remote data movement uses the accessor hash table to invoke front-end-generated getter/receiver callbacks against remapped team-relative image indices. Collectives delegate to `collective_subroutine.c`. Team formation allocates shared team metadata, assigns image mappings, updates `next_memid`, and manages active/formed-team stacks.

## Dependencies
- `caf_error.h`
- `counter_barrier`, `supervisor`, `teams_mgmt`, `thread_support`
- Standard atomics/builtins, descriptor helpers from `libgfortran`

## Integration points
This file is the central coordinator for every helper module in `caf/shmem/*`. It is also the concrete implementation of the compiler-visible `_gfortran_caf_*` ABI and therefore the main coupling point between GCC-generated coarray code and the SHMEM runtime substrate.

## Risks
- High complexity and many special cases around descriptors, mapping existing storage, team remapping, and overlap-safe self-copies.
- Heavy reliance on shared global state (`local`, `this_image`, `caf_current_team`, `next_memid`).
- Several operations use stack allocation with `__builtin_alloca`, making stack size a real failure mode.
- Atomics are currently hard-coded around 32-bit values (`assert(kind == 4)`).

## Test/build signals
- Broadest validation surface in the subset: coarray allocation/deallocation, remote component access, collectives, locks/events, failed-image reporting, and team tests all exercise this file.
- Build correctness depends on the whole SHMEM support stack linking and on descriptor macros remaining compatible with the front end.
