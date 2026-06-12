# Research: sources/linux/arch/x86/include/asm/iomap.h

## Purpose
Declares local PFN-to-I/O mappings and WC attribute helpers used by x86 iomap-style temporary mappings.

## Important APIs/Data Structures
- Exported or inline routines: `__iomap_local_pfn_prot`, `iomap_create_wc`, `iomap_free`
- Important macros/constants: `_ASM_X86_IOMAP_H`

## Control Flow
Callers create a local mapping for a PFN with a chosen page protection, optionally derive WC protections for a resource range, and free the mapping metadata when done.

## Dependencies
- Direct includes: `<linux/fs.h>`, `<linux/mm.h>`, `<linux/uaccess.h>`, `<linux/highmem.h>`, `<asm/cacheflush.h>`, `<asm/tlbflush.h>`.
- Build signal from the file itself: approximately 22 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Supports filesystem, block, or low-level memory-mapped I/O users that need temporary page-protected mappings or write-combining setup beyond plain `ioremap()`.

## Risks
These helpers are thin but operate on raw PFNs and protection bits, so misuse can create incorrect caching semantics or stale TLB state.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
