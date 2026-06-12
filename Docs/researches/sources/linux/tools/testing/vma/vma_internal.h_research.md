# Research: sources/linux/tools/testing/vma/vma_internal.h

## Purpose
This header is a user-space replacement for kernel `mm/vma_internal.h` in the VMA test harness. It prevents inclusion of the real kernel internal header while providing enough typedefs, configuration symbols, warning macros, and includes for kernel-derived VMA code to compile in tools/testing.

## Important APIs/Data Structures
The important definitions are `CONFIG_MMU`, `CONFIG_PER_VMA_LOCK`, `mm_flags_t`, `vma_flags_t`, `vm_flags_t`, `pgoff_t`, `pgprot_t`, and `vm_fault_t`. It maps `VM_WARN_ON*` and `VM_BUG_ON*` forms to harness `WARN_ON()`/`BUG_ON()` macros.

## Control Flow
There is no runtime control flow. Inclusion establishes the compatibility layer, then pulls in Linux list/maple-tree/mm/rbtree/refcount/slab headers followed by harness-specific `include/stubs.h`, `include/dup.h`, and `include/custom.h`.

## Dependencies
The header depends on test code defining `NUM_MM_FLAG_BITS` and `NUM_VMA_FLAG_BITS` before the typedefs are used. It also depends on local shim headers implementing missing kernel facilities and duplicated helpers.

## Integration Points
Every user-space VMA test or copied kernel helper that would otherwise include `mm/vma_internal.h` relies on this guard-compatible shim. Its header guard intentionally matches the kernel internal header to avoid duplicate definitions.

## Risks
The largest risk is drift from kernel typedefs and struct expectations. Because this file duplicates internal types before including other headers, ordering matters; adding a new kernel dependency may require another forward typedef or macro shim.

## Test/Build Signals
The main signal is compile success of the VMA test harness. Runtime failures in merge, mmap, or flag tests can also indicate that one of these shims no longer matches kernel semantics.
