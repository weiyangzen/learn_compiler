# Research: sources/gcc/libgfortran/intrinsics/stat.c

## Purpose
Implements `STAT`, `LSTAT`, and `FSTAT` intrinsics, filling a 13-element Fortran integer array with host `struct stat` fields.

## Important APIs and Data Structures
- `stat_i4_sub_0`, `stat_i8_sub_0`: internal helpers for pathname-based queries.
- `stat_i4_sub`, `stat_i8_sub`, `lstat_i4_sub`, `lstat_i8_sub`: subroutine interfaces.
- `stat_i4`, `stat_i8`, `lstat_i4`, `lstat_i8`: function interfaces returning status directly.
- `fstat_i4_sub`, `fstat_i8_sub`, `fstat_i4`, `fstat_i8`: unit-based status queries via file descriptors.
- `gfc_array_i4` / `gfc_array_i8`: rank-1 descriptors for the output `VALUES(13)` vector.

## Control Flow
Each path validates that `VALUES` is rank one and has extent at least 13. Pathname-based variants duplicate the Fortran string and call `stat` or `lstat` depending on availability and the requested mode. File-unit variants convert the Fortran unit to a C file descriptor through `unit_to_fd` and then call `fstat`. On success, the helper writes the standard field ordering into the result vector; 4-byte variants prefill `-1` and only write fields that fit in `INT32_MAX`, while 8-byte variants store native values directly and use `-1` only for absent optional fields such as block size or block count.

## Dependencies
- `libgfortran.h` for descriptors, `fc_strdup`, `unit_to_fd`, runtime errors, and export macros.
- `<sys/stat.h>` and `<errno.h>`.
- Feature macros such as `HAVE_STAT`, `HAVE_FSTAT`, `HAVE_LSTAT`, and struct-member presence checks.

## Integration Points
This file bridges Fortran I/O unit management with host filesystem metadata. The `FSTAT` side depends on the libgfortran unit table and file-handle layer; the pathname side depends on Fortran-to-C string conversion.

## Risks
- The 4-byte interfaces lose information by design when host fields exceed 32-bit range.
- Field ordering is ABI-visible and must remain stable for user code expecting the 13-entry vector contract.
- Portability relies on many autoconf-style `HAVE_STRUCT_STAT_*` checks; missing or misdetected members change returned sentinel values.

## Test/Build Signals
The dominant signals are compile-time feature guards and runtime overflow behavior. Good coverage includes large inode/file-size cases, symlink vs. non-symlink results, invalid units for `FSTAT`, and non-unit-stride output descriptors.
