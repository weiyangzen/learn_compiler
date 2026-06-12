# Research: sources/linux/arch/loongarch/mm/ioremap.c

## Purpose
This file implements the earliest LoongArch I/O remap and memremap helpers used before full ioremap infrastructure is needed. On this port, early mappings are simple direct translations into cached kernel virtual space.

## Important APIs/data structures
- `early_ioremap(phys_addr_t phys_addr, unsigned long size)`.
- `early_iounmap(void __iomem *addr, unsigned long size)`.
- `early_memremap_ro(resource_size_t phys_addr, unsigned long size)`.
- `early_memremap_prot(resource_size_t phys_addr, unsigned long size, unsigned long prot_val)`.

## Control flow
- `early_ioremap()` returns `TO_CACHE(phys_addr)` cast to `__iomem *`.
- `early_iounmap()` is a no-op because the mapping is not dynamically established here.
- Both `early_memremap_ro()` and `early_memremap_prot()` ignore protection differences and delegate to `early_memremap()`.

## Dependencies
- LoongArch address translation macros from `asm/io.h`.
- Generic early ioremap declarations from `asm-generic/early_ioremap.h`.

## Integration points
- Used during very early boot by code that must access physical resources before full VM/ioremap setup.
- Relies on LoongArch direct-mapped cached segments rather than constructing temporary page-table mappings.

## Risks
- `size` and `prot_val` are ignored in the direct-map path, so callers only get a coarse cached mapping.
- A no-op `early_iounmap()` is correct only while these mappings are aliases into the permanent direct map.
- Accessing MMIO with cached semantics would be unsafe if used outside the intended early-memory cases.

## Test/build signals
- Runtime signal: early boot code can read required physical tables or firmware data before full MM init.
- Structural signal: these helpers are intentionally tiny and depend on `TO_CACHE()` semantics for correctness.
