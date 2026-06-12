# Research: sources/linux/include/linux/sram.h

## Purpose
This small header declares SRAM executable-copy support, allowing code/data to be copied into SRAM-backed executable memory when the SRAM subsystem is enabled.

## Important APIs/Data Structures
The key API is `sram_exec_copy(struct gen_pool *pool, void *dst, void *src, size_t size)`. It forward-declares `struct gen_pool`.

## Control Flow
With `CONFIG_SRAM_EXEC`, callers use the external implementation. Without that option, the inline stub returns `NULL`, making the feature unavailable without additional runtime work.

## Dependencies
It depends on generic memory-pool allocation concepts through `struct gen_pool` and on the `CONFIG_SRAM_EXEC` build option.

## Integration Points
Platform or driver code that needs executable SRAM can call this helper after obtaining an SRAM gen_pool from platform resources.

## Risks
Risks include assuming executable SRAM is available when the config stub returns `NULL`, copying code with incorrect alignment or cache maintenance in the implementation, and using non-executable SRAM for code paths.

## Test/Build Signals
Signals include builds with and without `CONFIG_SRAM_EXEC`, platform tests that allocate/copy executable SRAM successfully, and fallback-path tests that handle a `NULL` return.
