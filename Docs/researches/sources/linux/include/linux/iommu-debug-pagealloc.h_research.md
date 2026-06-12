# Research: sources/linux/include/linux/iommu-debug-pagealloc.h

## Purpose
This header declares the IOMMU API debug page allocation sanitizer hook. It lets page allocation/free paths check that pages are not still mapped for IOMMU DMA when debug instrumentation is enabled.

## Important APIs/Data Structures
Under `CONFIG_IOMMU_DEBUG_PAGEALLOC`, it declares the static key `iommu_debug_initialized`, page extension operations `page_iommu_debug_ops`, and `__iommu_debug_check_unmapped()`. The public inline `iommu_debug_check_unmapped()` calls the slow checker only when the static branch is enabled. Disabled builds provide an empty inline.

## Control Flow
Callers invoke `iommu_debug_check_unmapped(page, numpages)`. If debug pagealloc support is enabled and initialized, the static branch dispatches to the real checker; otherwise the call is a cheap no-op.

## Dependencies
The header relies on static keys, `struct page`, page extension operations, and `CONFIG_IOMMU_DEBUG_PAGEALLOC`. Required declarations are expected from surrounding include context or implementation files.

## Integration Points
Memory management and IOMMU debugging code can use this hook to catch stale IOMMU mappings during page lifecycle transitions. The page extension operation integrates with page metadata infrastructure.

## Risks
The check is only active after the static key is enabled, so tests must confirm initialization. Incorrect use with wrong `numpages` can miss stale mappings or over-check unrelated pages. Disabled builds silently skip validation.

## Test/Build Signals
Build with and without `CONFIG_IOMMU_DEBUG_PAGEALLOC`. Runtime signals include intentional stale DMA/IOMMU mapping tests that trigger the checker, and normal page allocation/free stress tests without false positives.
