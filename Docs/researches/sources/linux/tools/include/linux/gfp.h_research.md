# Research: sources/linux/tools/include/linux/gfp.h

## Purpose
Provides lightweight allocation flag helpers for tools code.

## Important APIs/data structures
`default_gfp(...)` and `gfpflags_allow_blocking(gfp_t gfp_flags)`.

## Control flow
`default_gfp` uses variadic macro selection to choose a supplied flag or `GFP_KERNEL`. `gfpflags_allow_blocking` tests the `__GFP_DIRECT_RECLAIM` bit.

## Dependencies
Includes `linux/types.h` and `linux/gfp_types.h`.

## Integration points
Used by allocation wrappers that carry kernel GFP flags in tools code, including bitmap allocation defaults.

## Risks
The flags do not implement allocation policy by themselves; userspace allocators may ignore them except for helper decisions.

## Test/build signals
Compile tests for default argument behavior and unit checks for blocking vs nonblocking GFP masks.
