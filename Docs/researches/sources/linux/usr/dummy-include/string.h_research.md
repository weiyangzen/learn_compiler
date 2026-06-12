# Research: sources/linux/usr/dummy-include/string.h

## Purpose
Dummy userspace header used while building host tools in `usr/`, providing just enough of `string.h` for kernel initramfs utilities.

## Important APIs/data structures
Important declarations/macros include `#define _DUMMY_STRING_H`, `#define memset(_s, _c, _n) __builtin_memset(_s, _c, _n)`, `#define memcpy(_dest, _src, _n) __builtin_memcpy(_dest, _src, _n)`, `#define strlen(_s) __builtin_strlen(_s)`, `#include <stddef.h>`.

Observed top-level signals: `#define _DUMMY_STRING_H`, `#define memset(_s, _c, _n) __builtin_memset(_s, _c, _n)`, `#define memcpy(_dest, _src, _n) __builtin_memcpy(_dest, _src, _n)`, `#define strlen(_s) __builtin_strlen(_s)`.

## Control flow
No runtime control flow; it is selected by include path during host compilation when full libc/kernel headers are not desired.

## Dependencies
Direct dependencies: `#include <stddef.h>`.

## Integration points
Supports building `gen_init_cpio` and related host-side initramfs tooling in a controlled include environment.

## Risks
These headers are intentionally incomplete; using them outside the narrow host-tool build can hide missing real libc definitions.

## Test/build signals
Successful host compilation of `usr/gen_init_cpio` is the practical validation.
