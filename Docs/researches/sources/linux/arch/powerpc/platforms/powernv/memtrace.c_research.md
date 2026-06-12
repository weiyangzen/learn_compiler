# Research: sources/linux/arch/powerpc/platforms/powernv/memtrace.c

## Purpose
This file implements a PowerNV debugfs facility that carves out contiguous RAM at runtime and exposes it as uncached trace memory. It is meant for hardware tracing use cases that need stable, reserved physical memory outside normal kernel use.

## Important APIs/Data Structures
- `struct memtrace_entry`: per-node record of reserved memory, physical start, size, NUMA node, mapping, and debugfs directory.
- `memtrace_enable_set()` / `memtrace_enable_get()`: debugfs control plane for reserving or freeing trace memory.
- `memtrace_alloc_node()` and `memtrace_free()`: per-node allocation and release primitives.
- `memtrace_init_regions_runtime()`, `memtrace_init_debugfs()`, and `memtrace_free_regions()`: lifecycle management across all nodes.
- `memtrace_read()` and `memtrace_mmap()`: user access paths to the reserved memory contents.

## Control Flow
- `memtrace_init()` creates `debugfs/memtrace` and an `enable` file.
- Writing a nonzero size to `enable`:
  - Requires memory-block-size alignment.
  - Frees any existing reservation first.
  - Allocates one contiguous chunk per online NUMA node with `alloc_contig_pages()`.
  - Flushes data cache over the range before converting it to uncached use.
  - Marks pages `PageOffline`, removes the linear mapping, and records the region.
  - Maps each region with `ioremap()` and creates per-node debugfs files: `trace`, `start`, and `size`.
- Writing `0` to `enable` frees all regions in reverse order:
  - Removes IO mappings.
  - Recreates the linear mapping.
  - Clears `PageOffline`.
  - Returns the pages to the buddy via `free_contig_range()`.
- `memtrace_read()` copies trace bytes from the ioremap'd region, while `memtrace_mmap()` exposes the physical pages directly as noncached user mappings with bounds checks.

## Dependencies
- Contiguous page allocation, memory hotplug helpers, debugfs, NUMA iteration, and cache flush APIs.
- PowerPC architecture helpers `arch_remove_linear_mapping()` and `arch_create_linear_mapping()`.
- PowerNV `arch_debugfs_dir` as the parent debugfs directory.

## Integration Points
- Available only when `CONFIG_PPC_MEMTRACE` enables `memtrace.o`.
- Exposes a runtime operator interface through debugfs, not through normal kernel APIs.
- Coordinates with memory-hotplug style page state and direct-map manipulation so other subsystems avoid the reserved pages.

## Risks
- Removing and recreating linear mappings at runtime is invasive and architecture sensitive.
- Partial allocation or partial free can leave some nodes reserved while others fail, which the file tolerates but reports.
- Marking pages offline avoids normal kernel use, but external assumptions about direct-mapped RAM may still be stressed.
- Large cache flushes are chunked with rescheduling, but still expensive.

## Test/Build Signals
- Built only under `CONFIG_PPC_MEMTRACE`, which itself depends on PowerNV, memory hotplug, and contiguous allocation support.
- Registered with `machine_device_initcall(powernv, memtrace_init)`.
- Runtime validation is via debugfs object creation, successful node allocation logs, and readable/mappable per-node trace files.
