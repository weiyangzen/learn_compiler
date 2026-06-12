# Research: sources/linux/arch/x86/include/asm/pgtable_areas.h

## Purpose
Exports the common CPU entry area mapping constants that sit above the 32-bit-specific sublayout and below consumers that only need the final virtual ranges.

## Important APIs/Data Structures
- `CPU_ENTRY_AREA_RO_IDT`, `CPU_ENTRY_AREA_PER_CPU`, and `CPU_ENTRY_AREA_RO_IDT_VADDR` define the fixed placement of the read-only IDT page and the per-CPU entry mapping region.
- `CPU_ENTRY_AREA_MAP_SIZE` is architecture-dependent: on 32-bit it expands to the actual per-CPU region size, while on 64-bit it is a full `P4D_SIZE` slice.

## Control Flow
The only branch is `CONFIG_X86_32`, which decides whether the map size is computed from per-CPU entry areas or treated as a full top-level slice.

## Dependencies
- Includes: none.
- Configuration gates visible in this header: `CONFIG_X86_32`.

## Integration Points
- Consumed by entry, fixmap, and CPU-entry-area code that needs a stable virtual contract regardless of 32-bit or 64-bit layout details.

## Risks
- Wrong size calculations would collide with neighboring high-half mappings or under-map per-CPU entry structures.

## Test/Build Signals
- Cross-architecture build coverage for both x86_32 and x86_64 is the relevant signal.
