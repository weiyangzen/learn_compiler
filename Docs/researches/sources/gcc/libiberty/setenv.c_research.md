# Research: sources/gcc/libiberty/setenv.c

## Purpose
This file provides libiberty fallback implementations of `setenv` and `unsetenv` for platforms that lack suitable libc versions. It is explicitly a supplemental environment mutator, copied from older glibc code, and it warns that the implementation is not thread-safe.

## Important APIs and Data Structures
Exported functions:
- `int setenv(const char *name, const char *value, int replace)`
- `void unsetenv(const char *name)`

Key internal state:
- `static char **last_environ;` tracks whether the current environment array was allocated by this implementation, which determines whether it can be extended with `realloc`.

Support macros:
- `__environ` is mapped through `environ.h`.
- `LOCK` and `UNLOCK` are defined as no-ops, documenting MT-unsafety.
- `__set_errno(ev)` standardizes errno assignment.

## Control Flow
`setenv`:
- Scan `__environ` for an existing `name=...` entry while counting current entries.
- If the variable is absent, allocate a new environment vector with one extra slot plus terminator.
- Allocate storage for the new `name=value` string, copy existing entries if needed, append the new string, and publish the new environment.
- If the variable exists and `replace` is true, either overwrite in place or allocate a larger replacement string if the old slot is too short.

`unsetenv`:
- Walk the environment vector.
- When `name=` matches, shift all later pointers left by one.
- Continue scanning in case the variable appears multiple times.

## Dependencies
- Uses `config.h` feature checks and includes `ansidecl.h`, `environ.h`, standard libc headers, and errno support.
- Uses raw `malloc`, `realloc`, `free`, `memcpy`, `strncmp`, and `strlen`.

## Integration Points
- Acts as a portability shim for callers in libiberty/GCC that expect POSIX-like environment mutation APIs.
- Reads and writes the process-global `environ` vector directly, so all environment-consuming code in the process observes the changes immediately.

## Risks
- The file states the core risk plainly: it is MT-Unsafe because the lock macros are no-ops.
- It does not validate `name` for illegal characters such as `=` or empty strings, so callers must obey normal `setenv` preconditions.
- Environment growth can leak replaced strings because in-place replacement overwrites `*ep` without freeing the prior allocation; that mirrors "environment lives for process lifetime" assumptions but matters for repeated mutation.
- Direct `environ` mutation can race with other libraries or cached environment readers.

## Test and Build Signals
- Build-time selection relies on autoconf feature detection around native `setenv`/`unsetenv`.
- Error signaling is standard libc-style: returns `-1` and sets `errno` on allocation failure.
- The embedded documentation explicitly calls out MT-unsafety, which is an important contract for downstream tests and reviewers.
