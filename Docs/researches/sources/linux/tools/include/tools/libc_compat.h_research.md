# Research: sources/linux/tools/include/tools/libc_compat.h

## Purpose

`libc_compat.h` provides fallback libc compatibility helpers for Linux tools.

## Important APIs and Data Structures

The key API is inline `reallocarray(void *ptr, size_t nmemb, size_t size)`, implemented with overflow checking before calling `realloc()`.

## Control Flow

`reallocarray()` multiplies element count by element size using `check_mul_overflow()`. On overflow it returns `NULL`; otherwise it calls `realloc(ptr, bytes)`.

## Dependencies

The header includes `<stdlib.h>` and `<linux/overflow.h>`.

## Integration Points

Tools code can use `reallocarray()` even on libc versions that do not provide it, while still sharing the kernel-style overflow helper.

## Risks

On overflow the helper returns `NULL` but does not explicitly set `errno` here. Consumers must handle allocation failure uniformly. If the host libc already declares `reallocarray()`, duplicate definitions must be managed by include ordering or feature guards outside this file.

## Test and Build Signals

Signals include allocation growth tests, deliberate overflow tests, and builds against older libc environments lacking native `reallocarray()`.
