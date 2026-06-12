# Research: sources/linux/arch/riscv/mm/cacheflush.c

## Purpose
Implements instruction-cache flush coordination, cache-block operation size discovery, and userspace icache-flush context policy for RISC-V.

## Important APIs/data structures
- `flush_icache_all()`, `flush_icache_mm()`, `flush_icache_pte()`.
- Global block-size exports `riscv_cbom_block_size`, `riscv_cboz_block_size`, `riscv_cbop_block_size`.
- `riscv_init_cbo_blocksizes()` and `riscv_set_icache_flush_ctx()`.
- `mm->context.icache_stale_mask`, `force_icache_flush`, and per-thread `force_icache_flush`.

## Control flow
- Global flush does a local flush, orders prior writes with `RISCV_FENCE(w, o)`, then uses SBI or IPIs to flush remote harts.
- Per-mm flush marks all CPUs stale, clears the local bit after flushing locally, and only sends remote messages to harts actively executing the mm; inactive harts perform deferred flush later.
- `flush_icache_pte()` only flushes when a folio is not marked `PG_dcache_clean`.
- CBO block-size init reads device tree or ACPI RHCT and warns on mismatches.
- Userspace context policy toggles per-process or per-thread permission/obligation for fence.i-style behavior on SMP systems.

## Dependencies
- SMP/IPI machinery, SBI remote fence support, ACPI/DT hardware description parsing, and MM context state.

## Integration points
- Paired with deferred flush logic in `context.c`.
- Provides exported block sizes used by cache-maintenance and clear-page code.
- `prctl`-style userspace control uses `riscv_set_icache_flush_ctx()`.

## Risks
- Deferred icache invalidation relies on memory ordering between stale-mask updates and later local flushes.
- Mismatched CBO block sizes across harts are only warned about, not resolved.
- Userspace fence.i policy changes affect migration guarantees and can be misused.

## Test/build signals
- Runtime signals include correct self-modifying code behavior across CPUs, valid CBO block-size discovery, and deferred flush behavior on migrated tasks.
