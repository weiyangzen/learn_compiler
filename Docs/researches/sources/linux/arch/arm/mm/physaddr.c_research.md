# Research: sources/linux/arch/arm/mm/physaddr.c

## Purpose
Adds ARM-specific validation and symbol-safe wrappers around virtual-to-physical conversions.

## Important APIs/Data Structures
- `__virt_addr_valid(unsigned long x)`: local policy check for linear-map virtual addresses.
- `__virt_to_phys(unsigned long x)`: exported checked wrapper over `__virt_to_phys_nodebug()`.
- `__phys_addr_symbol(unsigned long x)`: exported kernel-symbol-only wrapper over `__pa_symbol_nodebug()`.

## Control Flow
- `__virt_addr_valid()` accepts early linear addresses before `high_memory` is initialized, normal linear-map addresses after initialization, and the special `MAX_DMA_ADDRESS` case.
- `__virt_to_phys()` warns when the address is not in the expected linear region, then still performs the conversion with the nodebug helper.
- `__phys_addr_symbol()` hard-checks that the input lies between `KERNEL_START` and `KERNEL_END` before converting.

## Dependencies
- ARM section and page definitions from `<asm/sections.h>` and `<asm/page.h>`.
- Generic warning/debug helpers like `WARN()` and `VIRTUAL_BUG_ON()`.
- Local MM internals through `mm.h`.

## Integration Points
- Exports conversion helpers used by wider ARM code and loadable components.
- Encodes the arch policy for when direct virtual-to-physical translation is valid, which matches assumptions made in noMMU and linear-map code paths.

## Risks
- `__virt_to_phys()` warns but still converts, so bad callers can keep working long enough to hide bugs until a platform with a different map fails.
- The special-case acceptance of `MAX_DMA_ADDRESS` is explicitly a compatibility hack and can mask conceptual misuse.

## Test/Build Signals
- Small, always-linked helper file with exported symbols.
- Runtime signals are warning noise for invalid conversions and correct behavior in early boot and DMA-adjacent callers.
