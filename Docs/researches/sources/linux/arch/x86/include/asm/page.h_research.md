# Research: sources/linux/arch/x86/include/asm/page.h

## Purpose
Provides x86 kernel page/address translation helpers and the top-level selection between 32-bit and 64-bit page implementation headers.

## Important APIs/Data Structures
- `copy_user_page()` and `vma_alloc_zeroed_movable_folio()` are the immediate page-allocation/copy helpers exposed here.
- `__pa()`, `__pa_nodebug()`, `__pa_symbol()`, `__va()`, `__boot_va()`, and `__boot_pa()` define the core x86 virtual/physical translation helpers.
- `virt_to_page()`, `virt_addr_valid()`, `pfn_to_kaddr()`, `__canonical_address()`, and `__is_canonical_address()` are the main address-validation and conversion helpers.
- `pfn_mapped[]` and `nr_pfn_mapped` export the mapped-PFN ranges tracked by x86 early memory setup.

## Control Flow
- The file dispatches to either `asm/page_64.h` or `asm/page_32.h` based on `CONFIG_X86_64`.
- The `__pa_symbol()` helper intentionally hides arithmetic from the compiler to avoid strict-overflow optimizations that would otherwise break physical-address derivation for symbols.
- Canonical-address helpers sign-extend a virtual address according to the active address width and compare it against the original.

## Dependencies
- Depends on x86 page-type headers, the 32/64-bit page implementation header, generic memory-model helpers, and `linux/range.h` for PFN range exports.

## Integration Points
- This is the standard include used by x86 memory-management code, low-level address conversion helpers, page-table setup, and code that checks whether a kernel virtual address is direct-mapped or canonical.
- The exposed PFN range arrays integrate with early memory mapping and validation logic.

## Risks
- Address-conversion helpers are central invariants. Using them on the wrong kind of address or changing their arithmetic semantics can break memory management globally.
- The comments around `__pa_symbol()` highlight a real compiler-optimization hazard, which is a sign that the macro is intentionally defensive.

## Test/Build Signals
- The primary build signals are `__KERNEL__` and `CONFIG_X86_64`.
- The inclusion of generic memory-model and getorder headers indicates this file is the x86 front door into broader MM helper infrastructure.
