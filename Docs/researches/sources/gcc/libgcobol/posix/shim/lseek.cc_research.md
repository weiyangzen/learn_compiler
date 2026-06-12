# Research: sources/gcc/libgcobol/posix/shim/lseek.cc

## Purpose
`lseek.cc` translates COBOL-defined seek-origin codes into the host libc `SEEK_*` constants before delegating to `lseek(2)`.

## Important APIs/data structures
- `extern "C" off_t posix_lseek(int fd, off_t offset, int whence)`.
- `static const std::map<int, int> whences` maps COBOL values `{2,4,8}` to `{SEEK_SET, SEEK_CUR, SEEK_END}`.

## Control flow
The function looks up the incoming `whence` in the static map. If found, it rewrites the argument to the libc value. If not found, it passes the original value through intentionally so `lseek(2)` performs the canonical rejection and sets `errno`. It then returns the direct result of `lseek`.

## Dependencies
- Uses `<unistd.h>` and `<sys/types.h>` for `lseek`/`off_t`.
- Uses C++ `std::map`.

## Integration points
- Works with COBOL-side constants that encode seek origin differently from the OS constants.
- Designed to pair with `posix_errno()` for failure inspection.

## Risks
- The mapping assumes a particular COBOL constant scheme; if those values change without updating this map, seeks will silently misbehave.
- Unknown values rely on OS rejection, which is pragmatic but shifts validation responsibility to callers.

## Test/build signals
- Tests should cover all mapped values and at least one invalid `whence`.
- Large-offset and negative-offset behavior should be validated on target platforms to ensure `off_t` width assumptions hold.
