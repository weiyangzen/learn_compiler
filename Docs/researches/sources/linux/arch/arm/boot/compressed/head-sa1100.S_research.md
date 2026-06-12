# Research: sources/linux/arch/arm/boot/compressed/head-sa1100.S

## Purpose
This startup fragment applies SA1100-specific cache and MMU shutdown handling before the common decompressor code runs. It exists because some SA1100 boot environments may hand over with caches or MMU already enabled.

## Important APIs/data structures
- `__SA1100_start` is the entry label merged into the decompressor start sequence.
- Optional `CONFIG_SA1100_COLLIE` logic overwrites `r7` with a fixed machine type.

## Control flow
- The code reads CP15 control state and skips work if write buffer, data cache, and MMU are already clear.
- Otherwise it walks a range of the currently executed memory to force cache lines into the same cache view, drains writeback, flushes I+D caches, and then clears MMU/cache bits in the control register.

## Dependencies
- Uses ARM CP15 operations and machine-type definitions.
- Included conditionally by the compressed Makefile for `CONFIG_ARCH_SA1100`.

## Integration points
- Runs before the generic decompressor C runtime and ensures the startup environment is sanitized for that code.

## Risks
- Early cache/MMU manipulation is highly hardware-specific; incorrect sequencing could self-corrupt the running decompressor.
- The hardcoded 16 KiB scan window is based on platform assumptions documented only in comments.

## Test/build signals
- Runtime validation is successful decompressor startup on SA1100-class hardware that may enter with caches/MMU enabled.
