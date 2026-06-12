# Research: sources/linux/tools/include/nolibc/errno.h

## Purpose

`errno.h` provides nolibc's errno storage, errno-setting macro, program invocation globals, and Linux errno constants.

## Important APIs and Data Structures

Important symbols are weak `int errno`, `SET_ERRNO(v)`, weak `program_invocation_name`, weak `program_invocation_short_name`, and `MAX_ERRNO`. Under `NOLIBC_IGNORE_ERRNO`, `SET_ERRNO()` becomes a no-op and program-name macros become empty strings.

## Control Flow

There is no runtime flow beyond assignments through `SET_ERRNO()`. The behavior is selected at preprocessing time depending on `NOLIBC_IGNORE_ERRNO`.

## Dependencies

The header includes `nolibc.h` and `<linux/errno.h>`, which in turn provides the Linux errno namespace.

## Integration Points

`sys.h` and syscall wrapper headers call `SET_ERRNO()` when converting negative kernel returns. `crt.h` initializes the program invocation globals, and `err.h` reports them.

## Risks

The weak errno symbol is intentionally small but may not behave like thread-local libc errno or shared errno across multiple translation units. Ignoring errno changes observable API behavior for callers that inspect it.

## Test and Build Signals

Signals include syscall failure tests setting expected errno values, builds with `NOLIBC_IGNORE_ERRNO`, and multi-file tests that document the weak/non-thread-local errno model.
