# Research: sources/linux/arch/powerpc/sysdev/msi_bitmap.c

## Purpose
Implements a generic bitmap allocator for MSI hardware IRQ numbers, with optional reservation from device-tree ranges and an embedded self-test mode.

## Important APIs/Data Structures
The core APIs are `msi_bitmap_alloc()`, `msi_bitmap_free()`, `msi_bitmap_alloc_hwirqs()`, `msi_bitmap_free_hwirqs()`, `msi_bitmap_reserve_hwirq()`, and `msi_bitmap_reserve_dt_hwirqs()`. The main data structure is `struct msi_bitmap`, which stores the bitmap pointer, lock, IRQ count, OF node, and allocation provenance.

## Control Flow
`msi_bitmap_alloc()` allocates and zeroes storage either from slab or memblock, initializes the spinlock, and retains the optional OF node. Allocation requests search for the next suitably aligned zero region, set the bits under the spinlock, and return the starting offset. `msi_bitmap_reserve_dt_hwirqs()` inverts the default meaning when `msi-available-ranges` exists: it first reserves the entire bitmap, then releases only the listed ranges. Under `CONFIG_MSI_BITMAP_SELFTEST`, a `late_initcall` runs basic allocation and fake-OF property tests.

## Dependencies
Depends on bitmap helpers, spinlocks, OF property access, memblock/slab allocation, and the `struct msi_bitmap` definition from `asm/msi_bitmap.h`.

## Integration Points
This allocator is reused by MPIC MSI code and any other PowerPC interrupt controller that wants a compact, alignment-aware hardware IRQ allocator.

## Risks
The DT property semantics are non-obvious because `msi-available-ranges` means "reserve everything else." Callers must also handle `-ENOMEM` and malformed-property failures correctly. If allocated from memblock, lifetime is effectively permanent.

## Test/Build Signals
This file is one of the few in the set with explicit tests: `CONFIG_MSI_BITMAP_SELFTEST` enables boot-time self-tests that exercise allocation, freeing, alignment behavior, and OF-range parsing.
