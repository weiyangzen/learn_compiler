# Research: sources/gcc/libgm2/libm2iso/ErrnoCategory.cc

## Purpose
This file classifies POSIX `errno` values for ISO Modula-2 I/O code. It provides coarse error predicates and a conversion from native `errno` integers into the `openResults` enum defined in `ChanConsts.h`.

## Important APIs/data structures
- Exported predicates: `m2iso_ErrnoCategory_IsErrnoHard`, `IsErrnoSoft`, `UnAvailable`.
- Exported mapper: `m2iso_ErrnoCategory_GetOpenResults`.
- Imported types/macros: `openResults` from `ChanConsts.h`, `EPERM`, `ENOENT`, `EACCES`, `ENOSPC`, and other `errno` constants.
- Runtime registration hooks: `m2iso_M2_ErrnoCategory_init/fini/dep/ctor`.

## Control flow
Each predicate is a simple membership test over a hard-coded set of `errno` constants, compiled only when `errno.h` or `sys/errno.h` is available. `GetOpenResults` first treats `0` as `opened`, then uses a `switch` to map selected error codes to ISO categories like `wrongPermissions`, `noSuchFile`, `wrongFileType`, `wrongFlags`, `tooManyOpen`, and `noRoomOnDevice`. Any unsupported or unknown code falls back to `otherProblem`. The constructor registers the module with the ISO runtime.

## Dependencies
- `config.h` for header availability macros.
- `ChanConsts.h` for the target enum.
- `errno.h`/`sys/errno.h` for platform error constants.
- `m2rts.h` for runtime module registration.

## Integration points
- Used by higher-level ISO I/O and channel modules that want semantic status values instead of raw `errno`.
- Shares the `openResults` contract with `wrapsock.c`.
- Participates in runtime-managed module discovery via `m2iso_M2RTS_RegisterModule`.

## Risks
- The mapping is partial by design; many `errno` values collapse into `otherProblem`, which loses detail.
- Error categorization is platform-sensitive because some constants are conditionally compiled.
- The hard/soft distinction is policy embedded in code rather than derived from a system table, so behavior may not match all callers’ expectations.

## Test/build signals
- Build success depends on `config.h` exposing at least one errno header.
- Runtime tests should verify representative mappings, especially `ENOENT`, `EACCES`, `EINVAL`, `EMFILE`, and `ENOSPC`.
- Module registration should keep the symbols linkable even when some platform constants are unavailable.
