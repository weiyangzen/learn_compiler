# Research: sources/linux/arch/x86/mm/kmsan_shadow.c

## Purpose
Provides x86-specific KMSAN shadow/origin storage for the CPU entry area, whose addresses do not have ordinary `struct page` backing and therefore need dedicated metadata arrays.

## Important APIs/data structures
- Per-CPU arrays:
  - `cpu_entry_area_shadow[CPU_ENTRY_AREA_SIZE]`
  - `cpu_entry_area_origin[CPU_ENTRY_AREA_SIZE]`
- The file relies on an external helper declaration `arch_kmsan_get_meta_or_null()` to map CPU entry area addresses into these arrays.

## Control flow
There is no executable control path in this file. It is a storage definition unit: at link/load time it allocates one per-CPU shadow array and one per-CPU origin array sized to the CPU entry area.

## Dependencies
- `CPU_ENTRY_AREA_SIZE` and entry-area layout from `asm/cpu_entry_area.h`.
- Generic KMSAN logic that queries architecture-specific metadata for special address ranges.
- Per-CPU definition support.

## Integration points
- Used by KMSAN’s x86 metadata lookup path for exception stacks and other CPU entry area contents.
- Complements the generic shadow/origin memory model where normal page-backed memory is insufficient.

## Risks
- Small but layout-sensitive: if CPU entry area sizing changes without corresponding metadata expectations, sanitizer reports could become wrong or crash-prone.

## Test/build signals
- Build-time signal is successful per-CPU allocation with the current entry-area size.
- Runtime validation comes indirectly from KMSAN being able to instrument exception-stack and CPU-entry-area accesses without missing metadata.
