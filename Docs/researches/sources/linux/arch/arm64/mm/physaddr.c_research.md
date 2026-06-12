# Research: sources/linux/arch/arm64/mm/physaddr.c

## Purpose
This file provides debug-checked ARM64 virtual-to-physical conversions for kernel virtual addresses and kernel symbols. It exports the canonical architecture helpers while adding range assertions around common misuse cases.

## Important APIs/Data Structures
- `__virt_to_phys(unsigned long x)` converts a kernel linear-map virtual address to physical.
- `__phys_addr_symbol(unsigned long x)` converts a kernel symbol virtual address to physical.
- Both functions are exported.

## Control Flow
- `__virt_to_phys()` strips tags, verifies the address is in the linear map with `__is_lm_address()`, warns if not, and then calls the nodebug conversion helper.
- `__phys_addr_symbol()` checks that the address lies within `[KERNEL_START, KERNEL_END]` and then delegates to `__pa_symbol_nodebug()`.

## Dependencies
- ARM64 memory-layout helpers from `<asm/memory.h>`.
- Generic bug/debug support including `WARN` and `VIRTUAL_BUG_ON`.

## Integration Points
- These exported helpers are the safe, architecture-visible conversion points used across ARM64 code that cannot rely on raw macros alone.
- The file sits between generic MM callers and the lower-level nodebug conversion primitives.

## Risks
- The helpers do not make invalid conversions safe; they merely diagnose misuse before returning the low-level translation.
- Distinguishing linear-map addresses from kernel-image symbol addresses matters on ARM64 because the mappings differ materially.

## Test/Build Signals
- `EXPORT_SYMBOL(__virt_to_phys)` and `EXPORT_SYMBOL(__phys_addr_symbol)` confirm broad use.
- Runtime misuse produces `WARN` or `VIRTUAL_BUG_ON` diagnostics, which are the main validation signals for this file.
