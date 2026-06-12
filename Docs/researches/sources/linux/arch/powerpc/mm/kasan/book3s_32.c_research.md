# Research: sources/linux/arch/powerpc/mm/kasan/book3s_32.c

## Purpose
Overrides the generic 32-bit KASAN region initializer for Book3S systems by preferentially mapping shadow memory with BATs before falling back to page tables.

## Important APIs and Data Structures
- The only entry point is `kasan_init_region()`.
- It uses BAT helpers `bat_block_size()`, `find_free_bat()`, `setbat()`, and `update_bats()`, alongside the generic `kasan_init_shadow_page_tables()` and `kasan_update_early_region()`.
- Temporary state centers on `k_nobat`, the point beyond which BAT coverage is no longer possible.

## Control Flow
The function computes the shadow range, then repeatedly allocates BAT-sized physical blocks and assigns them to free BAT slots while alignment and availability permit. Any remaining tail is backed by memblock-allocated page-backed shadow memory, page tables are initialized for the full range, the BAT-covered part is removed from the early-shadow alias, and individual PTEs are filled for the remainder before a final TLB flush and zeroing.

## Dependencies
Depends on Book3S 32-bit BAT infrastructure, memblock physical allocation, and the shared 32-bit KASAN page-table helpers defined in `init_32.c`.

## Integration Points
Chosen by the local `Makefile` on `CONFIG_PPC_BOOK3S_32`, this file replaces the weak generic `kasan_init_region()` so KASAN shadow mapping matches Book3S BAT capabilities.

## Risks
BAT slot exhaustion or incorrect BAT sizing would leave only partial shadow coverage. The handoff from BAT-covered shadow to paged shadow must also keep the early shadow aliases consistent or accesses will silently hit the wrong zero page.

## Test and Build Signals
Build selection is controlled by `CONFIG_PPC_BOOK3S_32`. A successful KASAN boot on 32-bit Book3S hardware is the practical validation.
