# Research: sources/linux/arch/arm64/kernel/pi/map_range.c

## Purpose
Provides the PI page-table builder used during the earliest arm64 mapping stages.

## Important APIs/Data Structures
Exports `map_range()` and `create_init_idmap()`. The important data abstractions are `pgprot_t`, `pte_t`, and the running physical page-table allocation pointer passed as `phys_addr_t *pte`.

## Control Flow
`map_range()` rounds addresses to pages, walks the target table level, recurses when the requested range cannot be represented at the current block granularity, allocates child tables on demand from the caller-provided physical pointer, and otherwise emits block/page descriptors with optional contiguous attributes. `create_init_idmap()` builds an executable idmap for text/inittext and a writable mapping for initdata-to-end, applying a caller-supplied clear mask when descriptor bits must be suppressed.

## Dependencies
Depends on arm64 page-table constants and macros plus PI globals like `_stext`, `__initdata_begin`, and `_end`.

## Integration Points
This file is called by both `head.S` PI setup and `map_kernel.c` to build the initial idmap, FDT map, and final runtime kernel mappings while the MMU environment is still being established.

## Risks
This is foundational paging code with no allocator or recovery layer behind it. Descriptor bit decisions such as contiguous mappings and the `clrmask` used for LPA2 transitions directly affect whether later MMU enablement works.

## Test/Build Signals
The file has no runtime logging; its build signal is the exported `create_init_idmap()` used by early assembly and PI C code.
