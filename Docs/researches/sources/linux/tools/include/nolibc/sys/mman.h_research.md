# Research: sources/linux/tools/include/nolibc/sys/mman.h

## Purpose

`sys/mman.h` implements nolibc memory-mapping wrappers for `mmap()`, `mremap()`, and `munmap()`.

## Important APIs and Data Structures

Important APIs are `_sys_mmap()`, `mmap()`, `_sys_mremap()`, `mremap()`, `_sys_munmap()`, and `munmap()`. Pointer-returning wrappers check for Linux error pointers in the `-4095` range and return `MAP_FAILED` on failure.

## Control Flow

`_sys_mmap()` selects `__NR_mmap2` when present and shifts the offset by 12 bits, otherwise it uses `__NR_mmap`. Public pointer wrappers translate error-pointer returns into `errno`. `munmap()` uses the standard integer `__sysret()` path.

## Dependencies

The header includes `../nolibc.h`, `../arch.h`, and `../sys.h`, and relies on mapping constants and `MAP_FAILED` from nolibc/Linux headers.

## Integration Points

`stdlib.h` uses these APIs to implement page-backed `malloc()` and `free()`. User programs also include this header through `nolibc.h` for direct mapping operations.

## Risks

Offset units differ between `mmap` and `mmap2`, so the shift must match the kernel ABI. Pointer error detection must not misclassify valid high addresses, and `mremap()` flag semantics are fully delegated to the kernel.

## Test and Build Signals

Signals include anonymous mapping tests, unmap tests, mapping failure errno checks, `mmap2` architecture builds, and allocator tests that depend on this wrapper.
