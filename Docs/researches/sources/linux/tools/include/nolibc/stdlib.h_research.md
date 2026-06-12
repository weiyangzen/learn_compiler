# Research: sources/linux/tools/include/nolibc/stdlib.h

## Purpose

`stdlib.h` supplies nolibc's minimal allocation, conversion, environment, process termination, and absolute-value helpers.

## Important APIs and Data Structures

Important items include `struct nolibc_heap`, `itoa_buffer`, `abs()`, `labs()`, `llabs()`, weak `abort()`, `atol()`, `atoi()`, `getenv()`, `malloc()`, `calloc()`, `realloc()`, `free()`, integer-to-string conversion helpers, and exit-related functions later in the file.

## Control Flow

Allocation rounds requests up to page size, uses `mmap()` for anonymous private memory, stores the mapping length before the user pointer, and frees with `munmap()`. `calloc()` checks multiplication overflow. `realloc()` reuses large-enough allocations or copies into a new mapping. Environment lookup scans `environ` initialized by `crt.h`.

## Dependencies

The header includes `std.h`, `arch.h`, `types.h`, `sys.h`, `string.h`, and `<linux/auxvec.h>`. It depends on `mmap()`, `munmap()`, `memcpy()`, signal/syscall helpers, and the runtime environment pointer.

## Integration Points

`stdio.h` uses conversion helpers, `string.h` forward-declares `malloc()` for duplication helpers, `stackprotector.h` calls `abort()`, and user programs get a small heap API through the nolibc umbrella.

## Risks

The allocator is page-granular and not a general-purpose malloc implementation; it has per-allocation mapping overhead and limited metadata. Conversion helpers are intentionally smaller than full libc, and runtime-disabled builds omit `getenv()`.

## Test and Build Signals

Signals include allocation/free/realloc tests, calloc overflow handling, environment lookup after `_start_c()`, abort behavior, numeric conversion checks, and builds with and without `NOLIBC_NO_RUNTIME`.
