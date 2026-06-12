# Research: sources/linux/drivers/gpu/drm/i915/gt/gen2_engine_cs.c

## Purpose
This file implements Gen2 through Gen5-era engine command streamer helpers for flushes, breadcrumbs, batch-buffer starts, and interrupt mask manipulation.

## Important APIs/Data Structures
Exported functions include `gen2_emit_flush()`, `gen4_emit_flush_rcs()`, `gen4_emit_flush_vcs()`, `gen2_emit_breadcrumb()`, `gen5_emit_breadcrumb()`, `i830_emit_bb_start()`, `gen2_emit_bb_start()`, `gen4_emit_bb_start()`, `gen2_irq_enable()`, `gen2_irq_disable()`, `gen5_irq_enable()`, and `gen5_irq_disable()`. The internal `__gen2_emit_breadcrumb()` emits status-page seqno writes and user interrupts.

## Control Flow
Flush helpers reserve ring space, write MI flush or pipe-control style command sequences, and advance the ring. Breadcrumb helpers emit flushes, scratch writes, final seqno writes, user interrupts, and update `rq->tail`. Batch start helpers encode security bits and, for i830, copy batches into scratch space to work around TLB invalidation issues before executing. IRQ helpers update legacy IMR masks or call Gen5 GT IRQ helpers.

## Dependencies
The file depends on request/ring APIs, engine registers, GPU command definitions, GT scratch offsets, GT IRQ helpers, and legacy hardware generation predicates.

## Integration Points
These functions are installed as engine callbacks for old platforms and are used by request submission, cache management, breadcrumb signaling, batch dispatch, and IRQ enable/disable flows.

## Risks
Sequences are hardware-workaround-heavy. The i830 batch copy path assumes sufficient scratch space and enforces a 256K batch limit. Security bit encoding differs between Gen2 and Gen4. Any ring length mismatch can corrupt command submission.

## Test/Build Signals
Build signals include successful references to old command macros and register helpers. Runtime signals are correct request completion, no ring-tail assertion failures, working flush/invalidate behavior, and interrupts firing through the expected IMR/GT paths.
