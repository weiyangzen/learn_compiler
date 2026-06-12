# Research: sources/linux/usr/dummy-include/stdint.h

## Purpose
Dummy userspace header used while building host tools in `usr/`, providing just enough of `stdint.h` for kernel initramfs utilities.

## Important APIs/data structures
Important declarations/macros include `#define _DUMMY_STDINT_H`, `#include <linux/types.h>`.

Observed top-level signals: `#define _DUMMY_STDINT_H`.

## Control flow
No runtime control flow; it is selected by include path during host compilation when full libc/kernel headers are not desired.

## Dependencies
Direct dependencies: `#include <linux/types.h>`.

## Integration points
Supports building `gen_init_cpio` and related host-side initramfs tooling in a controlled include environment.

## Risks
These headers are intentionally incomplete; using them outside the narrow host-tool build can hide missing real libc definitions.

## Test/build signals
Successful host compilation of `usr/gen_init_cpio` is the practical validation.
