# Research: sources/linux/arch/x86/include/asm/memtype.h

## Purpose
Declares the x86 PAT/memory-type reservation interface used to manage cacheability attributes for RAM and MMIO mappings.

## Important APIs/Data Structures
- `pat_enabled()`, `pat_bp_init()`, and `pat_cpu_init()` cover PAT capability and initialization.
- `memtype_reserve()`, `memtype_free()`, and `memtype_kernel_map_sync()` manage cache-mode reservations for physical ranges.
- `memtype_reserve_io()` and `memtype_free_io()` are the MMIO-oriented variants.
- `pat_pfn_immune_to_uc_mtrr()`, `x86_has_pat_wp()`, and `pgprot2cachemode()` expose PAT/MTRR interpretation helpers.

## Control Flow
- This file is declarative; control flow lives in the implementation, but the API shape makes the intended sequence clear: reserve a range, map or synchronize it, and later free the reservation.

## Dependencies
- Depends on `asm/pgtable_types.h` for `pgprot_t` and `enum page_cache_mode`.

## Integration Points
- Shared by PAT initialization, ioremap and device-mapping code, and code that needs to reconcile PAT behavior against MTRR constraints.
- The `pgprot2cachemode()` helper bridges page protection bits and the abstract cache-mode enum used in x86 memory-type bookkeeping.

## Risks
- Cache attribute aliasing bugs are notoriously subtle. Incorrect reserve/free pairing or mis-synchronized kernel mappings can leave the same physical range visible with conflicting cache modes.
- PAT and MTRR interactions vary by CPU generation, which is why the interface exposes immunity and write-protect capability helpers.

## Test/Build Signals
- Initialization entry points for boot CPU and per-CPU setup are the main build/runtime signals.
- Validation usually comes indirectly from PAT tests, device-mapping behavior, and successful MMIO cache-mode setup.
