# Research: sources/gcc/libgcobol/posix/shim/localtime.cc

## Purpose
`localtime.cc` adapts the libc `localtime` result into a COBOL-stable `struct posix_tm` layout defined in `tm.h`, avoiding direct exposure of the host `struct tm`.

## Important APIs/data structures
- `static struct posix_tm posix_tm;` is a single static result buffer shared across calls.
- `extern "C" struct posix_tm *posix_localtime(const time_t *timep, size_t size)` validates inputs, calls `localtime`, copies selected fields, and returns a pointer to the static buffer.
- `struct posix_tm` in `tm.h` contains the nine classic broken-down time fields: seconds, minutes, hours, month/day/year, weekday, yearday, and DST flag.

## Control flow
The wrapper asserts that `timep` is non-null and that the caller-supplied `size` matches `sizeof(posix_tm)`. It then calls `localtime`. On failure it returns `NULL`; on success it copies the libc `struct tm` fields into the static `posix_tm` buffer and returns that buffer address.

## Dependencies
- Standard C time support via `<time.h>`.
- Uses `<assert.h>` for contract enforcement.
- Depends on the repository-local `tm.h` layout.

## Integration points
- Provides a stable ABI for COBOL code that cannot safely consume host `struct tm`.
- Couples directly to `sources/gcc/libgcobol/posix/shim/tm.h` and any COBOL copybook that mirrors it.

## Risks
- The static result buffer makes the function non-reentrant and not thread-safe, matching `localtime`’s historical pitfalls.
- Assertions make layout mismatch a hard failure in debug/assert-enabled builds rather than a recoverable error.
- The shim intentionally ignores any libc `struct tm` extensions beyond the copied nine fields.

## Test/build signals
- Tests should validate both successful conversion and null return behavior for invalid timestamps.
- ABI tests should confirm COBOL-side struct size matches `sizeof(posix_tm)`.
- Multi-threaded use would need special scrutiny because the result storage is shared.
