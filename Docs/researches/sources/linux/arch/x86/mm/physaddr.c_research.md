# Research: sources/linux/arch/x86/mm/physaddr.c

## Purpose
This file implements x86 virtual-to-physical validation and translation helpers, with separate 32-bit and 64-bit behavior and extra debugging checks under `CONFIG_DEBUG_VIRTUAL`.

## Important APIs/data structures
- `__phys_addr()` converts a kernel virtual address to a physical address in debug builds.
- `__virt_addr_valid()` checks whether a kernel virtual address refers to valid RAM-backed kernel space.
- 64-bit logic distinguishes kernel-image/high mapping addresses from direct-map addresses using `__START_KERNEL_map` and `phys_base`.
- 32-bit logic checks `PAGE_OFFSET`, vmalloc space, and `FIXADDR_START`.

## Control flow
- On 64-bit, `__virt_addr_valid()` subtracts `__START_KERNEL_map`, chooses kernel-image vs direct-map translation, validates address bounds, and finishes with `pfn_valid()`.
- On 32-bit, it rejects low addresses, vmalloc addresses, and fixmap space, then validates the PFN from `PAGE_OFFSET`.
- Debug-only `__phys_addr()` versions add `VIRTUAL_BUG_ON()` and consistency checks around the same translation rules.

## Dependencies
- Uses `phys_addr_valid()` from `physaddr.h`.
- Depends on vmalloc detection, PFN validation, and arch constants like `PAGE_OFFSET`, `FIXADDR_START`, `KERNEL_IMAGE_SIZE`, and `phys_base`.

## Integration points
- Other x86 MM code uses these helpers indirectly through standard translation macros and validation routines.
- `set_memory.c` contains related address-translation fallbacks like `slow_virt_to_phys()` for cases where `__pa()` is insufficient.

## Risks
- The direct-map vs kernel-image split on x86_64 is subtle; regressions here can invalidate many address assumptions.
- Debug and non-debug builds expose slightly different surfaces because `__phys_addr()` is only present under `CONFIG_DEBUG_VIRTUAL`.

## Test/build signals
- Build coverage comes from core x86 MM linkage.
- Runtime failures in debug builds surface as `VIRTUAL_BUG_ON()` or `BUG_ON()` assertions rather than local selftests.
