# Research: sources/gcc/libgfortran/io/lock.c

## Purpose
Provides small lifecycle helpers used at the edges of I/O entry points: resetting library return flags on entry and freeing namelist metadata attached to a transfer descriptor.

## Important APIs/Data Structures
- `library_start(st_parameter_common *cmp)`: normalizes the error-return bits before a runtime I/O routine proceeds.
- `free_ionml(st_parameter_dt *dtp)`: walks and frees the linked `namelist_info` list stored in `dtp->u.p.ionml`.
- `namelist_info`: linked structure with `var_name`, optional rank metadata (`dim`, `ls`), and `next`.

## Control Flow
- `library_start` is intentionally tiny. If the caller is already in `IOPARM_LIBRETURN_ERROR` mode it returns immediately; otherwise it clears the return-status mask so the current statement starts from a clean state.
- `free_ionml` checks whether `dtp->u.p.ionml` is non-null, iterates the linked list, frees each node's owned strings and rank arrays, and finally nulls the head pointer.

## Dependencies
- `io.h` provides `st_parameter_common`, `st_parameter_dt`, `IOPARM_LIBRETURN_*`, and `namelist_info`.
- Uses plain `free` from the C runtime.

## Integration Points
- `library_start` is called by statement entry points such as `st_inquire` and `st_open`, so it is part of the standard prologue contract for libgfortran I/O routines.
- `free_ionml` complements namelist construction performed elsewhere and is declared in `io.h` for cleanup from transfer shutdown paths.

## Risks
- Despite the filename, this file no longer contains actual lock manipulation; the name is historical and can mislead maintainers.
- `free_ionml` assumes ownership of `var_name`, `dim`, and `ls` for every node. Any future sharing of those allocations would require changing this cleanup logic.
- `library_start` is small but central: incorrect flag semantics here would affect all callers that rely on error masking behavior.

## Test/Build Signals
- Minimal code surface means correctness is mostly inferred by successful use from many callers rather than dedicated logic branches.
- `free_ionml` is wired into the public internal prototype list in `io.h`, indicating build-time linkage expectations.
- No tests were run here; practical coverage would come from namelist-heavy tests and error-handling tests around statement prologues.
