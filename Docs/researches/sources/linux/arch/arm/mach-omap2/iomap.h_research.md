# Research: sources/linux/arch/arm/mach-omap2/iomap.h

## Purpose
Defines the static virtual-address translation scheme used by OMAP2+ early MMIO mappings. It converts SoC physical bus windows into predetermined kernel virtual addresses and publishes per-family region sizes for `io.c`.

## Important APIs/Data Structures
- Translation macros such as `OMAP2_L3_IO_ADDRESS(pa)`, `OMAP2_L4_IO_ADDRESS(pa)`, `OMAP4_L3_IO_ADDRESS(pa)`, and `AM33XX_L4_WK_IO_ADDRESS(pa)`.
- Per-family mapping constants like `L3_24XX_PHYS/VIRT/SIZE`, `L4_34XX_*`, `L3_44XX_*`, `L4_WK_54XX_*`, and DRA7-specific windows.
- The header is data-only; it defines no functions or structs.

## Control Flow
Header only. `io.c` consumes these constants to populate `map_desc` tables and to convert fixed physical register bases into early virtual addresses before dynamic `ioremap()` use becomes common.

## Dependencies
- Requires SoC physical base constants from `omap24xx.h`, `omap34xx.h`, `omap44xx.h`, and `omap54xx.h`.
- Uses ARM MMIO typing helpers like `IOMEM()` and size macros such as `SZ_1M`, `SZ_4M`, and `SZ_2M`.

## Integration Points
- Central input to `io.c` static mapping tables and early `omap2_set_globals_*()` calls.
- Shared by SMP and wakeup code that uses `OMAP2_L4_IO_ADDRESS()` for very early fixed mappings.
- DRA7 mappings are intentionally sparse and documented to avoid mapping large hole-filled regions.

## Risks
- These are hard-coded architectural assumptions; stale TRM knowledge or wrong offsets can create silent aliasing or impossible early boot failures.
- Some comments note intentionally oversized section mappings for alignment/performance reasons, which can mask waste or accidental overlap.
- No type-safe separation exists between families, so misuse of a family macro in the wrong build can still compile.

## Test/Build Signals
- No runtime logic; validation happens indirectly when `io.c` builds and boards boot with correct MMIO access.
- The large amount of family-specific constants and explanatory comments signal that this header is part of the early memory-map contract, not optional documentation.
