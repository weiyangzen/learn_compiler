# Research: sources/linux/arch/mips/include/asm/mach-tx49xx/ioremap.h

## Purpose
This header provides TX49xx-specific `ioremap` shortcuts for a narrow directly mapped physical window. It allows generic MIPS I/O mapping code to bypass full virtual mapping setup when an address falls into the platform's hardwired direct-map segment.

## Important APIs/data structures
- `plat_ioremap(phys_addr_t offset, unsigned long size, unsigned long flags)`: returns a directly usable MMIO pointer for eligible addresses, otherwise `NULL` to fall back to generic mapping.
- `plat_iounmap(const volatile void __iomem *addr)`: reports whether an address belongs to the direct-map region and therefore needs no real unmap.
- `TXX9_DIRECTMAP_BASE`: fixed direct-map base, selected differently for 32-bit and 64-bit builds.

## Control flow
1. `plat_ioremap()` checks whether `offset` lies in `[TXX9_DIRECTMAP_BASE, TXX9_DIRECTMAP_BASE + 0x400000)`.
2. If it does, the function returns the address cast as an MMIO pointer.
3. Otherwise it returns `NULL`, signaling the core `ioremap` path to continue.
4. `plat_iounmap()` performs a range-style predicate to recognize these direct-mapped addresses.

## Dependencies
- Includes `<linux/types.h>` for `phys_addr_t`.
- Integrates with generic MIPS/Linux `ioremap` plumbing that probes `plat_ioremap` and `plat_iounmap`.

## Integration points
- Used implicitly by architecture I/O mapping code on TX49xx systems.
- Pairs with TX49xx `spaces.h` and port-mangling headers that establish the platform's address-space conventions.

## Risks
- The pointer casts truncate via `(int)offset`, which is deliberate for the address model but brittle if assumptions about address width or sign-extension change.
- The accepted window is only 4 MiB wide; any device outside it silently falls back to slower generic mapping.
- Returning raw cast addresses assumes that the direct-map attributes are already correct for MMIO.

## Test/build signals
- Build signal is successful linkage of architecture `ioremap` with these inlines.
- Runtime signals include MMIO devices inside the direct-map window functioning without explicit TLB-backed mappings and no double-unmap behavior.
