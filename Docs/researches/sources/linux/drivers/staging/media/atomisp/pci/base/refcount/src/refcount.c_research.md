# Research: sources/linux/drivers/staging/media/atomisp/pci/base/refcount/src/refcount.c

## Purpose
Implements the CSS `ia_css_ptr` reference-counting table and frees HMM allocations when counts reach zero or the table is uninitialized.

## Important APIs/Data Structures
Uses static `myrefcount`, containing `ia_css_refcount_entry` items with `count`, `data`, and `id`. Implements all APIs declared by `ia_css_refcount.h`.

## Control Flow
Init allocates and zeros a fixed table. Increment finds an existing entry or first free slot, validates id, and bumps count. Decrement validates id, decrements, and calls `hmm_free()` at zero. Clear scans entries by id and calls the supplied clear function. Uninit frees remaining data and the table.

## Dependencies
Depends on `hmm.h`, `ia_css_refcount.h`, `sh_css_defs.h`, `platform_support.h`, `assert_support.h`, and `ia_css_debug.h`.

## Integration Points
Ties CSS pointer lifetime to HMM memory management and debug tracing.

## Risks
Global static state is not locked. Table exhaustion relies on assertions and returns `mmgr_NULL`. `ia_css_refcount_clear()` asserts zero count after invoking cleanup, so leaked references surface late.

## Test/Build Signals
Build validates HMM/debug symbols. Runtime signals include no HMM leaks on pipeline teardown, no id mismatch errors, and successful cleanup under repeated stream create/destroy.
