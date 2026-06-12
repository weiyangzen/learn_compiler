# Research: sources/linux/arch/powerpc/include/asm/kexec_ranges.h

## Purpose
Declares helpers for constructing and editing PowerPC crash-memory range lists. It is a utility interface used by kexec/crashdump code when building usable, reserved, and excluded memory maps.

## Important APIs/Data Structures
- `MEM_RANGE_CHUNK_SZ` defines the allocation growth unit for memory-range tables.
- APIs include `sort_memory_ranges()`, `realloc_mem_ranges()`, `add_mem_range()`, `remove_mem_range()`, `get_exclude_memory_ranges()`, `get_reserved_memory_ranges()`, `get_crash_memory_ranges()`, and `get_usable_memory_ranges()`.

## Control Flow
- Callers grow a `struct crash_mem` array as needed, add or remove ranges, then sort and optionally merge them.
- Specialized getters populate the table with subsets needed by crash or kexec image construction.

## Dependencies
- Depends on `struct crash_mem`, boolean type support, and the broader kexec/crashdump implementation.

## Integration Points
- Used by PowerPC kexec/kdump code to prepare exclusion and usable-memory lists before image placement or elfcorehdr generation.

## Risks
- Range editing bugs can cause overlap with reserved areas or omit needed crash memory.
- The API mutates pointer-to-pointer tables, so allocation failure handling matters.

## Test/Build Signals
- Build coverage comes from kexec/crashdump configurations.
- Runtime validation should exercise sorted/merged range generation and exclusion correctness during crash-kernel loading.
