# Research: sources/linux/drivers/misc/sram-exec.c

## Purpose
`sram-exec.c` provides helper support for SRAM regions marked `protect-exec`. It lets the generic SRAM driver maintain executable SRAM pools that are normally read-only/executable and temporarily made writable/non-executable while code is copied into them.

## Important APIs/Data Structures
The file exports `sram_exec_copy()` with `EXPORT_SYMBOL_GPL()`. It also provides `sram_check_protect_exec()` and `sram_add_protect_exec()` for `sram.c`. A global `exec_pool_list` of `struct sram_partition` entries is protected by `exec_pool_list_mutex`; each partition also uses its own `part->lock`.

## Control Flow
`sram_check_protect_exec()` verifies that a protect-exec block starts and ends on page boundaries. `sram_add_protect_exec()` links the partition into the global executable-pool list. `sram_exec_copy()` finds the partition for a supplied gen_pool, verifies the destination range belongs to that pool, changes the backing SRAM pages to NX and RW, copies code through architecture `fncpy()`, then restores ROX permissions and returns the callable copied address.

## Dependencies
This file depends on the generic SRAM private structures in `sram.h`, genalloc pool address checks, page permission helpers from `set_memory.h`, and architecture `fncpy()` support. It only builds when `CONFIG_SRAM_EXEC` enables the declarations in `sram.h`.

## Integration Points
`sram.c` calls the check/add helpers when a device-tree reserved SRAM block has `protect-exec`. Other kernel code can obtain the gen_pool for that block and call `sram_exec_copy()` to safely place executable code into SRAM without leaving memory writable and executable at the same time.

## Risks
Permission changes operate from `part->base` over `PAGE_ALIGN(size)`, not from the destination offset, so callers must respect page-aligned protect-exec regions and avoid unexpected overlap. The function returns `NULL` on any failure but does not restore partially changed permissions if a middle permission transition fails after NX/RW changes. The global pool lookup walks all entries and does not break after match.

## Test/Build Signals
Build requires `CONFIG_SRAM_EXEC` and an architecture defining `fncpy`. Runtime validation should cover page-alignment rejection, successful registration from `sram.c`, `gen_pool_has_addr()` rejection for out-of-range destinations, permission toggling success, and execution of copied SRAM code on a supported platform.
