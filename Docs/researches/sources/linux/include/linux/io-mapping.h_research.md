# Research: sources/linux/include/linux/io-mapping.h

## Purpose
This header defines `io_mapping`, an abstraction for efficiently mapping individual pages of an I/O device into CPU address space, generally with write-combining attributes. It supports both architectures with atomic/fixmap-style I/O mappings and fallback full-range `ioremap_wc()` mappings.

## Important APIs/Data Structures
`struct io_mapping` stores physical `base`, `size`, page protection `prot`, and fallback `iomem` virtual base. Creation and destruction are handled by `io_mapping_init_wc()`, `io_mapping_create_wc()`, `io_mapping_fini()`, and `io_mapping_free()`. Mapping helpers include `io_mapping_map_atomic_wc()`, `io_mapping_unmap_atomic()`, `io_mapping_map_local_wc()`, `io_mapping_unmap_local()`, `io_mapping_map_wc()`, and `io_mapping_unmap()`.

## Control Flow
On `CONFIG_HAVE_ATOMIC_IOMAP`, initialization reserves WC mapping metadata with `iomap_create_wc()`, atomic/local mapping translates a physical page via `__iomap_local_pfn_prot()`, and unmap uses `kunmap_local_indexed()`. Atomic mappings disable page faults and either preemption or migration depending on RT configuration. Without atomic iomap support, initialization maps the whole range with `ioremap_wc()`, and map helpers return offsets inside that permanent mapping.

## Dependencies
The header depends on memory allocation, bug checks, `linux/io.h`, page-table protection helpers, page definitions, and architecture iomap support when `CONFIG_HAVE_ATOMIC_IOMAP` is enabled. The fallback path also includes `linux/uaccess.h`.

## Integration Points
Graphics and other high-throughput device drivers can map small windows of large MMIO apertures without permanently consuming virtual address space on constrained systems. The API integrates with standard `ioremap_wc()` and local kmap-style semantics.

## Risks
Offsets are checked with `BUG_ON(offset >= mapping->size)`, so invalid callers can crash the kernel. Atomic mappings require strict pairing with unmap and cannot sleep while page faults/preemption or migration are disabled. The fallback path maps the full range, which may be unsuitable for very large apertures on small virtual address systems.

## Test/Build Signals
Builds should cover both `CONFIG_HAVE_ATOMIC_IOMAP` and fallback paths. Runtime tests should verify map/unmap pairing, WC behavior, offset bounds, and behavior under PREEMPT_RT where migration disabling replaces preemption disabling.
