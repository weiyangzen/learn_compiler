# Research: sources/gcc/libgo/go/syscall/signame.c

## Purpose
This file converts a numeric signal value into a Go `String` with a human-readable name. It wraps libc `strsignal` when available and falls back to formatting `signal <n>` when no symbolic name is available.

## Important APIs/Data Structures
- Exported function `Signame(intgo sig)` mapped to `syscall.Signame`
- Uses Go runtime `String` struct with fields `str` and `len`
- Allocates memory using `runtime_mallocgc`
- Optional libc API `strsignal`

## Control Flow
`Signame`:
1. Tries `strsignal(sig)` when `HAVE_STRSIGNAL` is defined.
2. Falls back to `snprintf(buf, ..., "signal %ld", (long)sig)` if no name is available.
3. Computes the string length with `__builtin_strlen`.
4. Allocates Go-managed memory with `runtime_mallocgc`.
5. Copies the bytes with `__builtin_memcpy`.
6. Lowercases the first letter if the string starts with capital-lowercase form like `Bad`, preserving all-caps names such as `STREAM`.
7. Returns the populated `String`.

## Dependencies
- `<string.h>`
- `runtime.h`, `arch.h`, `malloc.h`
- Optional `strsignal` availability via `HAVE_STRSIGNAL`
- Go runtime allocator and string layout

## Integration Points
- Bridges libc signal naming into the Go `syscall` package.
- Allocating through `runtime_mallocgc` ensures the returned bytes are owned by the Go runtime rather than transient C storage.
- The lowercase normalization aligns libc-provided names with Go-style presentation expectations.

## Risks
- `strsignal` availability and returned wording are platform-dependent, so output can vary before normalization.
- The function does not append a terminating NUL in the allocated Go string storage, which is correct for Go strings but unsuitable for later C reuse without care.
- It assumes `data[1]` is readable when checking title-case normalization; that is valid for all non-empty strings produced here but is an implicit contract.

## Test/Build Signals
- Conditional use of `HAVE_STRSIGNAL` and runtime allocation indicate this is portability glue, not business logic.
- The fallback formatting ensures deterministic behavior even on platforms without `strsignal`, which is useful for syscall package tests.
