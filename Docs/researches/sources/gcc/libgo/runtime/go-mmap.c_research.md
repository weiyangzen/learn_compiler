# Research: sources/gcc/libgo/runtime/go-mmap.c

## Purpose
This file provides a stable runtime wrapper around libc `mmap`/`mmap64` differences.

## Important APIs/Data Structures
The only API is `__go_mmap(void *addr, uintptr_t length, int32_t prot, int32_t flags, int32_t fd, uintptr_t offset)`.

## Control Flow
The wrapper simply forwards its normalized argument types to `mmap` and returns the result pointer.

## Dependencies
It depends on `<sys/mman.h>` and platform C library support for `mmap` with the expected argument conversions.

## Integration Points
This is used by Go runtime code that wants one consistent C symbol regardless of whether the host C library exposes `mmap`, `mmap64`, or differing `off_t` widths behind the scenes.

## Risks
The wrapper hides ABI variation but does not validate overflow or platform-specific offset semantics. If a target’s real mmap signature diverges further, this adapter may be insufficient.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
