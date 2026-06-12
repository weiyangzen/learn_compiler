# Research: sources/libtool/libltdl/lt__alloc.c

## Purpose
This file centralizes libltdl's internal heap-allocation behavior behind wrapper functions and a replaceable fatal-allocation callback. It gives the rest of the library a uniform way to react to out-of-memory conditions.

## Important APIs/Data Structures
- `void (*lt__alloc_die)(void)`: global callback invoked when allocation fails.
- `lt__malloc(size_t)`: malloc wrapper.
- `lt__zalloc(size_t)`: malloc plus zero-fill.
- `lt__realloc(void *, size_t)`: realloc wrapper.
- `lt__memdup(const void *, size_t)`: heap-copy utility.
- `lt__strdup(const char *)`: string duplication helper.
- `alloc_die_default()`: default callback that prints `"Out of memory.\n"` to `stderr` and terminates with `EXIT_FAILURE`.

## Control Flow
- At startup, `lt__alloc_die` points at `alloc_die_default`.
- `lt__malloc` and `lt__realloc` call the underlying C allocator and invoke `(*lt__alloc_die)()` when it returns `NULL`.
- `lt__zalloc` delegates to `lt__malloc` and zeroes the allocated block with `memset`.
- `lt__memdup` allocates a destination with `lt__malloc` and copies bytes with `memcpy`.
- `lt__strdup` builds on `lt__memdup` using `strlen(string) + 1`.
- `ltdl.c` overrides `lt__alloc_die` during `lt_dlinit` with `lt__alloc_die_callback`, converting OOM into libltdl error state instead of unconditional process exit.

## Dependencies
- Internal headers: `lt__private.h`, `lt__alloc.h`.
- C library: `malloc`, `realloc`, `memset`, `memcpy`, `strlen`, `fprintf`, `exit`.
- `stderr`/`EXIT_FAILURE` from `<stdio.h>` and standard library facilities pulled via private headers.

## Integration Points
- Almost every file in this subset depends indirectly on these wrappers through macros like `MALLOC`, `REALLOC`, `FREE`, or direct calls to `lt__zalloc`/`lt__strdup`.
- `lt_dlloader.c` explicitly checks for `slist_box` failure and manually calls `(*lt__alloc_die)()` to align boxed-list allocation failures with the same policy.
- `ltdl.c` relies on the nonfatal callback override so it can propagate `NO_MEMORY` via `lt_dlerror`.

## Risks
- The wrappers assume the callback either aborts or leaves the caller able to detect failure. Some functions, such as `lt__malloc`, still return the null pointer after invoking the callback, so callers must not assume the callback always terminates.
- `lt__strdup` assumes `string` is non-null; there is no defensive null handling here.
- The callback is global and mutable, so concurrent reconfiguration would not be thread-safe.

## Test/Build Signals
- This file is part of `libltdl_libltdl_la_SOURCES` and `libltdl_libltdlc_la_SOURCES` in `ltdl.mk`, so the wrappers are core runtime infrastructure.
- `ltdl.c`'s comments explicitly describe why the callback must be overridden: some callers continue after allocation failure instead of aborting.
