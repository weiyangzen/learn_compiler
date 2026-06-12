# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/iostat.h

## Purpose

`iostat.h` declares the runtime mapping from IOSTAT integer values to human-readable error strings.

## Important APIs/Data Structures

- `IostatErrorString(int)` returns a diagnostic string for an IOSTAT code.
- The actual code constants come from `flang/Runtime/iostat-consts.h`.

## Control Flow

I/O code records integer status values during statement execution. Consumers can call `IostatErrorString` to convert those values into messages for diagnostics or `IOMSG=` support.

## Dependencies

It depends on Flang API attributes and generated/public IOSTAT constants.

## Integration Points

`IoErrorHandler` and I/O statement implementations use these constants and string mapping when reporting Fortran-specific I/O conditions.

## Risks

The string mapping must stay synchronized with the constants header. Unknown or platform errno-derived values need sensible fallback behavior in the implementation.

## Test/Build Signals

Tests should verify expected strings for standard runtime IOSTAT constants and reasonable output for generic or errno values.
