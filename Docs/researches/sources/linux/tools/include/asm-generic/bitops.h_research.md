# Research: sources/linux/tools/include/asm-generic/bitops.h

## Purpose

`bitops.h` aggregates generic bit operation helpers for Linux tools headers.

## Important APIs and Data Structures

- It includes first/last bit helpers: `__ffs`, `__ffz`, `fls`, `__fls`, and `fls64`.
- It includes population-count helpers through `hweight.h`.
- It includes atomic and non-atomic bit operation headers.
- It enforces inclusion through `<linux/bitops.h>` via `_TOOLS_LINUX_BITOPS_H_`.

## Control Flow

There is no runtime control flow. The header builds a complete bitops API by inclusion composition and rejects direct inclusion after the foundational helpers are included.

## Dependencies

It depends on the tools asm-generic bitops subheaders and the wrapper macro from `linux/bitops.h`.

## Integration Points

This is the generic backend for userspace tools that need kernel-style bit operations without including kernel internal headers directly.

## Risks

Direct include rejection means include order matters. The aggregate only includes the functions copied into the tools tree, so it may lag kernel `asm-generic/bitops.h` if new helpers are needed.

## Test and Build Signals

Compile signals include successful inclusion via `<linux/bitops.h>` and availability of find-bit, hweight, atomic, and non-atomic helpers to tools code.
