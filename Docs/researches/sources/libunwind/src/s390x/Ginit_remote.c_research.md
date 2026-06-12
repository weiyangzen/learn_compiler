# Research: sources/libunwind/src/s390x/Ginit_remote.c

## Purpose
Initializes an S390X cursor against an arbitrary address space. It is the remote/synthetic counterpart to local initialization and preserves a special convention when the caller uses the local singleton through the remote API.

## Important APIs/Data Structures
Main API is `unw_init_remote(unw_cursor_t *cursor, unw_addr_space_t as, void *as_arg)`. Important state is `c->dwarf.as`, `c->dwarf.as_arg`, and optional `c->uc`.

## Control Flow
Rejects the operation in local-only builds. Otherwise it ensures backend init has run, binds `c->dwarf.as`, then either stores the cursor itself plus a local `ucontext` pointer when `as == unw_local_addr_space`, or stores `as_arg` directly and clears `c->uc` for true remote accessors. It finishes by calling `common_init(c, 0)`.

## Dependencies
Depends on `init.h`, `unwind_i.h`, and the backend’s local singleton conventions.

## Integration Points
Integrates generic remote cursor setup with the S390X backend while preserving the special local-address-space argument convention.

## Risks
Main risk is subtle local-vs-remote argument plumbing.

## Test/Build Signals
Runtime signal is correct behavior for both true remote accessors and the special case of routing `unw_local_addr_space` through the remote API.
