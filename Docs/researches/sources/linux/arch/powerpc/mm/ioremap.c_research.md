# Research: sources/linux/arch/powerpc/mm/ioremap.c

## Purpose
Provides the generic PowerPC front-end for `ioremap` variants. It selects the page protection and delegates actual mapping placement to architecture-specific `__ioremap_caller()` implementations.

## Important APIs and Data Structures
- Exports `ioremap()`, `ioremap_wc()`, and `ioremap_prot()`, plus non-exported `ioremap_coherent()` and `early_ioremap_range()`.
- Uses global `ioremap_bot` as the early allocator watermark.
- Protection translation relies on `pgprot_*` helpers and `pte_mkdirty()` to preserve writable-kernel semantics.

## Control Flow
Each public `ioremap*` variant computes an appropriate `pgprot_t`, captures the return address for diagnostics, and forwards to `__ioremap_caller()`. `ioremap_prot()` additionally normalizes writable mappings to dirty PTE form. `early_ioremap_range()` directly maps pages one by one via `map_kernel_page()` with NX applied to the chosen protection.

## Dependencies
Depends on generic IO and vmalloc headers plus architecture `map_kernel_page()` and per-arch `__ioremap_caller()` backends. The file itself is policy-only and does not choose a virtual address.

## Integration Points
Driver-visible `ioremap*` APIs come through here before landing in 32-bit or 64-bit backend code. Early-boot mapping support is shared with those backends via `early_ioremap_range()`.

## Risks
The file assumes the backend will enforce architecture-specific exclusions such as RAM remapping rules and 4K-PFN hacks. Mistakes in protection normalization could leave writable mappings without expected dirty semantics in kernel PTEs.

## Test and Build Signals
`ioremap`, `ioremap_wc`, and `ioremap_prot` are exported symbols. Runtime usage is ubiquitous through driver MMIO mapping paths.
