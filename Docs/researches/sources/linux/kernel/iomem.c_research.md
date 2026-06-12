# Research: sources/linux/kernel/iomem.c

## Purpose
Provides `memremap()` and managed variants for mapping physical I/O memory that does not have I/O side effects and can be accessed through normal pointers rather than `__iomem`.

## Important APIs/data structures
Public APIs are `memremap()`, `memunmap()`, `devm_memremap()`, and `devm_memunmap()`. Local helpers include default `arch_memremap_wb()`, `arch_memremap_can_ram_remap()`, `try_ram_remap()`, and devres release/match callbacks.

## Control flow
`memremap()` rejects empty flags and mixed System RAM ranges. With `MEMREMAP_WB`, it first tries to return a direct-map address for valid non-highmem RAM when the architecture permits it; otherwise it falls back to `arch_memremap_wb()`. If the range is RAM and the caller requested only non-WB mappings, it warns and fails to avoid aliasing System RAM. WT and WC mappings then fall through to `ioremap_wt()` or `ioremap_wc()`. `memunmap()` only calls `iounmap()` for ioremap addresses.

## Dependencies
Depends on resource intersection checks, page validity/highmem checks, architecture overrides, ioremap variants, direct-map `__va()`, and devres.

## Integration points
Used by drivers and subsystems needing cacheable or write-combined memory mappings with normal pointer semantics. Devres wrappers bind mappings to device lifetime.

## Risks
Incorrect flags can create cache aliasing with System RAM; the code warns and rejects several unsafe cases. Direct-map returns must not be passed to `iounmap()`, hence `is_ioremap_addr()` gate in `memunmap()`. Architecture defaults may be too weak for platforms with special memory encryption or aliasing rules unless overridden.

## Test/build signals
Build requires architecture ioremap support. Runtime signals include successful direct-map return for WB RAM, rejected mixed ranges, correct `ERR_PTR(-ENXIO)` from managed mapping failures, and automatic unmap on device teardown.
