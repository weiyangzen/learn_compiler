# Research: sources/linux/arch/arc/mm/ioremap.c

## Purpose
Implements ARC-specific `ioremap`/`ioremap_prot`/`iounmap` policy, including the optimization that elides MMU mappings for hardware-uncached address windows.

## Important APIs/Data Structures
- `arc_uncached_addr_space()` classifies physical addresses as already uncached, using ARCompact fixed windows or ARCv2 peripheral aperture bounds.
- Exports `ioremap()`, `ioremap_prot()`, and `iounmap()`.

## Control Flow
- `ioremap()` returns the physical address directly when the target is already in uncached hardware space; otherwise it delegates to `ioremap_prot()` with noncached page protection.
- `ioremap_prot()` always forces noncached semantics but preserves caller-supplied permission bits.
- `iounmap()` is a no-op for directly returned uncached addresses and delegates only for MMU-backed mappings.

## Dependencies
- Depends on peripheral aperture globals from `cache.c` and generic vmalloc/ioremap helpers.

## Integration Points
- Used by drivers and generic I/O mapping code on ARC.
- The uncached-space classification must agree with hardware IOC/peripheral decode setup.

## Risks
- Returning raw physical addresses is only safe inside the architecture's uncached windows.
- The direct-cast path assumes a 32-bit-addressable uncached region even if `phys_addr_t` is wider elsewhere.

## Test/Build Signals
- Runtime signals include correct device MMIO behavior and absence of duplicate MMU mappings for uncached windows.
- Exported symbols provide straightforward link-time validation.
