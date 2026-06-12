# Research: sources/llvm-project/flang/include/flang/Runtime/extensions.h

## Purpose
Declares C-coded entry points for legacy and vendor Fortran extensions, many with Fortran-style external names that eventually may be implemented in Fortran.

## Important APIs/Data Structures
- Name macro `FORTRAN_PROCEDURE_NAME(name)` appends an underscore for legacy Fortran symbol spelling.
- Time/system extensions: `dsecnds_`, `Dsecnds`, `secnds_`, `Secnds`, `time`, `mclock_`, `Sleep`.
- I/O/system wrappers: `flush_`, `Flush`, `Fseek`, `Ftell`, `fnum_`, `access_`, `Chdir`, `Perror`.
- Process/user helpers: `GetGID`, `GetUID`, `iargc_`, `getarg_`, `getlog_`, `hostnm_`, `Signal`.
- Memory/random/debug helpers: `Malloc`, `Free`, `Irand`, `Rand`, `srand_`, `ShowDescriptor`.

## Control Flow
Calls enter either legacy Fortran-mangled symbols or `_FortranA...` runtime symbols. Most routines wrap OS or C library behavior, sometimes translating Fortran character arguments represented as pointer plus length.

## Dependencies
Includes `entry-names.h`, `<cstddef>`, and `<cstdint>`. Platform conditionals define `uid_t`/`gid_t` when system headers are unavailable and omit `access_` on Windows.

## Integration Points
Used by lowering and compatibility libraries for GNU, PGI, and flang extension procedures. Some routines overlap with standard runtime facilities in `command.h`, `time-intrinsic.h`, and I/O support.

## Risks
These interfaces are portability-sensitive and expose legacy ABI spellings. Character length conventions, errno behavior, unavailable UID/GID types, and Windows omissions need careful handling. Random and signal APIs can have process-global side effects.

## Test/Build Signals
Tests should cover symbol spelling, character length handling, OS wrapper success/failure status, Windows/POSIX conditional builds, descriptor debug printing, and random seed compatibility for extension routines.
