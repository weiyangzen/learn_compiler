# Research: sources/linux/tools/include/linux/gfp_types.h

## Purpose
Defines the GFP allocation flag bit layout and common GFP flag combinations for tools.

## Important APIs/data structures
Internal bit enum `___GFP_*_BIT`, raw masks `___GFP_*`, typed public masks `__GFP_*`, `__GFP_BITS_SHIFT`, `__GFP_BITS_MASK`, and combinations such as `GFP_ATOMIC`, `GFP_KERNEL`, `GFP_NOWAIT`, `GFP_NOIO`, `GFP_NOFS`, `GFP_USER`, `GFP_HIGHUSER`, and transparent hugepage masks.

## Control flow
Preprocessor conditionals add or zero KASAN and lockdep-related flags depending on configuration. Public flags cast raw bit masks to `gfp_t`.

## Dependencies
Includes `linux/bits.h` and relies on `gfp_t` from `linux/types.h` in normal inclusion.

## Integration points
Consumed by `linux/gfp.h` and allocation-like APIs in tools code that preserve kernel flag names.

## Risks
These are compatibility constants; userspace allocation behavior is not implied. Config-dependent bits can change numeric masks between builds.

## Test/build signals
Compile-time checks for expected combinations and config variants; consumers should test any policy derived from `gfpflags_allow_blocking`.
