# Research: sources/llvm-project/flang-rt/lib/runtime/stat.cpp

## Purpose

`stat.cpp` centralizes Fortran runtime `STAT=` code handling. It maps runtime status constants to diagnostic strings, writes optional `ERRMSG=` character descriptors, and decides whether an error should be returned or converted into a fatal runtime crash.

## Important APIs/Data Structures

- `StatErrorString(int stat)` returns a message string for known `Stat*` constants or `nullptr` for unknown codes.
- `ToErrmsg(const Descriptor *errmsg, int stat)` writes a status message into a scalar default-character descriptor and blank-pads it.
- `ReturnError(Terminator &, int stat, const Descriptor *errmsg, bool hasStat)` returns status when `STAT=` is present or no error occurred, otherwise crashes.
- Status constants include descriptor errors, allocation errors, coarray image/lock states, environment errors, `MOVE_ALLOC` misuse, and bad pointer deallocation.

## Control Flow

`ReturnError` is the main policy function. If `stat` is `StatOk` or the caller has a `STAT=` variable, it delegates to `ToErrmsg` and returns the code. Without `STAT=`, it looks up the error string and crashes with either the mapped message or an invalid-code diagnostic.

`ToErrmsg` writes only for non-ok status and a valid allocated scalar default-character descriptor. It truncates the message if the buffer is too short, otherwise copies the message and pads the rest with blanks.

## Dependencies

- `flang-rt/runtime/stat.h` declares status constants and helper APIs.
- `Descriptor`, `TypeCode`, and `TypeCategory` validate and write `ERRMSG=`.
- `Terminator` handles fatal diagnostics.
- Runtime `strlen`, `memcpy`, and `memset` avoid libc/STL abstraction dependencies.

## Integration Points

- Allocation, deallocation, descriptor, environment, and coarray runtime paths call `ReturnError` to implement Fortran `STAT=` and `ERRMSG=` semantics.
- `ToErrmsg` is also useful for APIs that always return a status but optionally fill `ERRMSG=`.
- Descriptor validation here must match lowering expectations for scalar default-character `ERRMSG=` arguments.

## Risks

- Unknown status values produce no `ERRMSG=` text and can fatal-crash as invalid Fortran runtime `STAT=` codes when `STAT=` is absent.
- `ToErrmsg` silently ignores invalid `ERRMSG=` descriptors, which is consistent with defensive runtime behavior but can hide caller bugs.
- Message truncation does not add an explicit terminator because Fortran character values are fixed length; consumers expecting C strings would misread it.

## Test/Build Signals

- Tests should verify every known `Stat*` mapping, truncation, blank padding, and no-write behavior for `StatOk`.
- Error paths should cover `ReturnError` with and without `STAT=` and with unknown status codes.
- Descriptor tests should include invalid type, rank, null base address, and too-short character buffers.
