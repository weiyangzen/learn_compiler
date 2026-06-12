# Research: sources/gcc/libgcobol/posix/bin/sizeofs.c

## Purpose
`sizeofs.c` is a tiny inspection program that reports the host C library sizes of filesystem-related types and `struct timespec`. It appears intended to help verify the COBOL-facing POSIX shim layouts and type choices.

## Important APIs/data structures
- `main` prints `sizeof(...)` for:
  - `dev_t`, `ino_t`, `mode_t`, `nlink_t`, `uid_t`, `gid_t`, `off_t`, `blksize_t`, `blkcnt_t`, `time_t`, and `struct timespec`.
- Includes `<fcntl.h>`, `<time.h>`, `<unistd.h>`, `<sys/stat.h>`, and `<sys/types.h>` to bring those typedefs into scope.

## Control flow
Execution is linear: compute each `sizeof`, print it, then exit `0`. There is no argument handling despite `argc/argv` being present.

## Dependencies
- Depends on the host libc and kernel headers for the actual type definitions.
- Uses standard C `printf`.

## Integration points
- Supports manual ABI investigation for files like `sources/gcc/libgcobol/posix/shim/stat.h` and `stat.cc`.
- Useful when tuning or verifying the width assumptions chosen for COBOL-compatible surrogate structs.

## Risks
- Output is platform-specific and not a portable contract by itself.
- It prints `dev_t` twice, suggesting it is a diagnostic convenience rather than polished infrastructure.
- Running it does not prove field offsets or signedness, only sizes.

## Test/build signals
- Successful compilation confirms the relevant POSIX headers are available on the host.
- Useful validation is comparing its output against the fixed-width choices in `stat.h` and any generated COBOL copybook layout.
- Discrepancies should prompt targeted ABI checks rather than automatic code changes.
