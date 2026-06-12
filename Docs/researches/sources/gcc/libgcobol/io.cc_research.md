# Research: sources/gcc/libgcobol/io.cc

## Purpose

`io.cc` implements the runtime mapping from internal or OS-level file failures into COBOL file status codes. The file is intentionally small and focused: it exports a single C ABI function, `__gg__file_status_word`, which either returns a passed-through `file_status_t` or translates `errno` values into the runtime’s COBOL-facing status vocabulary.

This makes `io.cc` the adaptation layer between POSIX/C library error reporting and libgcobol file-status semantics.

## Important APIs and Data Structures

- `extern "C" file_status_t __gg__file_status_word(enum file_status_t status, int error_number);`
  - Primary and only exported API in this file.
  - If `status != FsErrno`, returns `status` unchanged.
  - If `status == FsErrno`, maps `error_number` through a `switch`.

- `file_status_t`
  - Enum declared in `io.h`.
  - Encodes the two-digit COBOL file status taxonomy, plus the sentinel `FsErrno`.

- `errno` constants
  - The switch handles values such as `EACCES`, `EDQUOT`, `EEXIST`, `EINVAL`, `ENOENT`, `ENOSPC`, `EPERM`, and others.

## Control Flow

The function has a simple two-stage flow:

1. Fast path: if the caller already supplied a concrete `file_status_t`, return it directly.
2. Mapping path: if the caller supplied `FsErrno`, inspect `error_number` and map it to a COBOL status.

The mapping is implemented as a single `switch` with grouped outcomes:

- Access/permission style errors map to `FsNoAccess`.
- Size/capacity/boundary errors map to `FsBoundary`.
- Missing-path and missing-device style errors map to `FsNoFile`.
- Invalid file type or shape mismatches map to `FsWrongType`.
- Interrupts, resource exhaustion, and unsupported operations mostly map to `FsOsError`.

The default case is intentionally fatal:

- It calls `perror`.
- It prints an additional diagnostic to `stderr`.
- It calls `abort()`.

So the function assumes the `errno` universe is closed over the handled cases; unknown values are treated as a programming/runtime maintenance failure, not as a recoverable condition.

## Dependencies

Direct dependencies are minimal:

- `config.h`
- `io.h`
- Standard headers: `<cstdio>`, `<cstdlib>`, `<cerrno>`, `<cstdbool>`, `<cstdint>`

The functional dependency is mainly on the enum definitions in `io.h` and the host platform’s `errno` values.

## Integration Points

- File I/O runtime code elsewhere in libgcobol can call `__gg__file_status_word(FsErrno, errno)` after failed OS operations.
- Compiler-generated file handling code can also pass through already-computed statuses, using the same API as a normalization point.
- The function establishes the contract used by COBOL file status registers, so higher-level open/read/write/rewrite/delete code depends on its exact mappings.

## Risks

- Unknown `errno` values abort the process. That is safe for surfacing missing mappings during development, but operationally severe if a platform emits an unhandled code.
- Mapping policy is opinionated and lossy. Multiple distinct OS errors collapse to the same COBOL status, so higher layers lose detail.
- Portability risk exists because `errno` sets vary somewhat across systems; the switch may need maintenance for non-Linux or future libc environments.
- The comment mentions a behavior for “high bit set to 1, and the rest to errno” for unaccounted `errno` values, but the implementation currently aborts instead. That comment/implementation mismatch is a maintenance hazard.

## Test/Build Signals

- The file is straightforward to compile on any platform providing the referenced `errno` constants.
- There are no in-file tests, static assertions, or fallback mappings.
- The abort-on-default behavior acts as a built-in signal during testing that the status table is incomplete for the current environment.
