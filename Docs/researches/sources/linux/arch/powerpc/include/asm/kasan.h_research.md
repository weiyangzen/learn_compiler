# Research: sources/linux/arch/powerpc/include/asm/kasan.h

## Purpose
Defines PowerPC KASAN naming helpers, shadow-memory geometry, and initialization entry points. It adapts generic KASAN support to PowerPC address-space layout and assembly symbol naming.

## Important APIs/Data Structures
- `_GLOBAL_KASAN`, `_GLOBAL_TOC_KASAN`, and `EXPORT_SYMBOL_KASAN` handle symbol naming differences when KASAN memintrinsics use prefixed helper names.
- `KASAN_SHADOW_SCALE_SHIFT`, `KASAN_KERN_START`, `KASAN_SHADOW_START`, `KASAN_SHADOW_OFFSET`, and `KASAN_SHADOW_END` define shadow placement.
- Initialization APIs: `kasan_early_init()`, `kasan_mmu_init()`, `kasan_init()`, `kasan_late_init()`, `kasan_update_early_region()`, `kasan_init_shadow_page_tables()`, and `kasan_init_region()`.

## Control Flow
- Build-time config selects whether assembly/global symbol names are rewritten with `__` prefixes.
- Shadow-memory range differs for PPC32, Book3S-64, and other 64-bit cases.
- Boot code can perform early setup, MMU shadow setup, normal initialization, and later initialization through the exported stages.
- When `CONFIG_KASAN` is off, several entry points become no-ops.

## Dependencies
- Depends on page layout definitions, configured shadow offset, and optional `CONFIG_EXECMEM`.

## Integration Points
- Used by early boot memory setup, KASAN runtime initialization, and any code that needs to establish shadow mappings for new regions.

## Risks
- Shadow-range math is architecture-specific and easy to break with unrelated VA layout changes.
- Early-init and MMU-init sequencing is critical because KASAN needs mappings before normal memory instrumentation becomes safe.

## Test/Build Signals
- Compile-time coverage is broad for KASAN-enabled builds.
- Runtime validation includes early boot with KASAN, shadow-page-table setup, and detecting invalid memory accesses in PPC-specific address ranges.
