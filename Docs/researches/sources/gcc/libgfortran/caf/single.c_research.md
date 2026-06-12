# Research: sources/gcc/libgfortran/caf/single.c

## Purpose
This file implements the single-image `libcaf` backend for GNU Fortran coarrays. Instead of performing distributed communication, it satisfies the `libcaf` ABI by treating every operation as local memory access on image 1, while still preserving token management, team bookkeeping, error/status conventions, and callback-based accessor dispatch.

## Important APIs/Data Structures
- `struct caf_single_token` is the core registration record. It stores the registered memory pointer, an optional `gfc_descriptor_t *` for allocatable arrays, and an `owning_memory` bit that decides whether deregistration frees the memory.
- `struct caf_single_team` models team nesting with `parent`, `team_no`, `index`, and a linked list of team-owned coarray allocations.
- `struct accessor_hash_t` stores a hash plus one callback pointer in a union of `getter_t`, `is_present_t`, and `receiver_t`. The table is collected during registration, sorted, then queried by `bsearch`.
- Exported runtime entry points cover the expected libcaf surface: initialization/finalization, registration, syncs, stop/error-stop, collective stubs, remote get/send/transfer helpers, atomics, events, locks, random initialization, and team operations.
- Global state is concentrated in `caf_static_list`, `caf_team_stack`, `caf_initial_team`, `caf_teams_formed`, and the accessor hash table state/capacity counters.

## Control Flow
- `_gfortran_caf_init` lazily creates the initial team stack node through `init_caf_team_stack`. `_gfortran_caf_finalize` frees the accessor table, all statically tracked registrations, and both active/formed team lists.
- `_gfortran_caf_register` chooses an allocation strategy from `caf_register_t`: `calloc` for locks/events, `malloc` for regular storage, `NULL` for register-only mode, and descriptor-backed storage for map-existing mode. It creates a token unless the mode is allocate-only, marks ownership, updates the descriptor base address, and records the token either in `caf_static_list` or the current team's allocation list.
- `_gfortran_caf_deregister` frees owned memory, nulls descriptor data pointers when appropriate, unlinks team allocations, and supports a deallocate-only mode that detaches memory ownership without destroying the token.
- Sync and collective entry points are effectively no-ops in the single-image backend. They only execute a compiler memory barrier and set `stat = 0` when applicable.
- Accessor registration is two-phase. `_gfortran_caf_register_accessor` appends hash/callback pairs, `_gfortran_caf_register_accessors_finish` sorts them with `qsort`, and `_gfortran_caf_get_remote_function_index` resolves a hash to an index with `bsearch`.
- Remote access emulation routes through callback tables. `_gfortran_caf_get_from_remote`, `_gfortran_caf_send_to_remote`, and `_gfortran_caf_transfer_between_remotes` validate team membership with `check_team`, build temporary callback tokens for extra data, and invoke registered getter/receiver functions against local memory or descriptors.
- Atomic/event/lock operations directly manipulate local memory. Atomics use GCC `__atomic_*` builtins on 32-bit values, events increment/decrement a `uint32_t` counter, and locks are simple boolean slots with `stat`/`errmsg` error reporting.
- Team operations form a stack discipline. `_gfortran_caf_form_team` allocates a detached team, `_gfortran_caf_change_team` moves it from the formed list to the active stack, and `_gfortran_caf_end_team` deregisters all team-owned coarrays with deallocate-only semantics before returning the team record to the formed list.

## Dependencies
- Includes `libcaf.h` for `caf_token_t`, `caf_team_t`, registration enums, descriptor helpers, and status codes.
- Uses standard C library facilities from `stdio.h`, `stdlib.h`, `string.h`, `stdarg.h`, `stdint.h`, and `assert.h`.
- Relies on GCC descriptor macros such as `GFC_DESCRIPTOR_DATA`, `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, and `GFC_FULL_ARRAY_DESCRIPTOR`.
- Calls external runtime hooks `_gfortran_report_exception` and `_gfortran_random_init`.
- Uses GCC atomics and inline assembler memory clobbers instead of platform-specific synchronization primitives.

## Integration Points
- The file is the single-image implementation behind the compiler-generated libcaf calls; every `_gfortran_caf_*` symbol matches runtime entry points expected by generated Fortran code.
- Descriptor-aware registration/deregistration updates the descriptor base address directly, so allocatable/pointer descriptors remain coherent with runtime-owned storage.
- Accessor callbacks are registered elsewhere and then executed here to implement remote component/section addressing without embedding descriptor traversal logic into this backend.
- Team validation through `check_team` ties this file to the runtime's team-number and team-handle conventions.

## Risks
- `caf_internal_error` forwards to `caf_runtime_error (msg, args)` on the no-`stat` path even though `caf_runtime_error` is a variadic function, not a `va_list` consumer. That call shape is fragile and can misformat or mis-handle the original arguments.
- Locking is only a boolean load/store, not an atomic compare-and-swap. That is acceptable for a single-image backend but would be incorrect if this file were reused in any concurrent multi-threaded context that expected lock atomicity.
- `_gfortran_caf_event_wait` subtracts the requested count immediately instead of blocking; this matches a degenerate single-image interpretation but does not model waiting semantics.
- Accessor hashes are sorted and searched, but the file does not detect duplicate hashes. A collision would resolve to whichever matching entry `bsearch` finds.
- Many collectives and sync operations are stubs. Correctness depends on the surrounding build selecting this file only for the explicit single-image runtime.

## Test/Build Signals
- The file contains an optional `GFC_CAF_CHECK` block that enables additional runtime checks for invalid image indices during `SYNC IMAGES`.
- Comments explicitly state this backend is a functional fallback and that `-fcoarray=single` is preferred for performance, which is a build-selection signal rather than a self-test.
- There are no file-local tests here; confidence comes from ABI completeness, `assert(kind == 4)` guards on atomic operations, and successful integration with compiler-generated libcaf entry points.
