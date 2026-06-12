# Research: sources/linux/arch/parisc/mm/ioremap.c

## Purpose
Implements PARISC-specific `ioremap_prot()` behavior, including EISA address extension and a guard against remapping ordinary RAM that is still in active use.

## Important APIs/Data Structures
Exported routine: `ioremap_prot()`, also exported with `EXPORT_SYMBOL`.
Important helpers: `virt_to_phys(high_memory)`, `__va()`, `virt_to_page()`, `PageReserved()`, and `generic_ioremap_prot()`.
Key inputs: `phys_addr`, `size`, and caller-supplied page protection `prot`.

## Control Flow
If `CONFIG_EISA` is enabled, the function first rewrites certain legacy bus address ranges with the PARISC extension bits expected for EISA access. It then refuses to map physical addresses below `high_memory` unless every covered page is reserved, preventing accidental aliasing of normal system RAM.
When the request passes those checks, it delegates to `generic_ioremap_prot()` for the actual virtual mapping.

## Dependencies
Direct includes: vmalloc, errno, module, io, and MM headers.
The implementation depends on generic I/O remap helpers and page metadata from the core MM subsystem.

## Integration Points
Architecture and driver code that calls `ioremap_prot()` receives this PARISC safety policy automatically. The routine complements the rest of the PARISC MM setup by ensuring device mappings do not overlap active normal memory.

## Risks
The RAM exclusion logic is conservative but subtle: it permits reserved low memory, so incorrect page reservation state could still allow unsafe mappings. The EISA special cases are architecture-specific and easy to regress if legacy address windows change or are misunderstood.

## Test/Build Signals
Build signal: successful export and compilation against generic I/O APIs.
Behavioral signals: device mappings succeed for valid MMIO/EISA ranges, while attempts to map active normal RAM return `NULL` rather than aliasing kernel memory.
