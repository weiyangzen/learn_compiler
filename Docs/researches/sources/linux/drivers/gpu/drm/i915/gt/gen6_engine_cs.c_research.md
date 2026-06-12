# Research: sources/linux/drivers/gpu/drm/i915/gt/gen6_engine_cs.c

## Purpose
This file implements Gen6/Gen7/Haswell engine command streamer helpers for render and non-render flushes, breadcrumbs, batch starts, and IRQ control.

## Important APIs/Data Structures
Important functions include `gen6_emit_flush_rcs()`, `gen6_emit_breadcrumb_rcs()`, `gen6_emit_flush_xcs()`, `gen6_emit_flush_vcs()`, `gen6_emit_bb_start()`, `hsw_emit_bb_start()`, plus Gen7 breadcrumb/flush and IRQ helpers declared by the header. Internal helpers include `gen6_emit_post_sync_nonzero_flush()`, `mi_flush_dw()`, and `gen6_flush_dw()`.

## Control Flow
Render flushes first emit Sandy Bridge PIPE_CONTROL workaround sequences, then build flush/invalidate flags from `EMIT_FLUSH` and `EMIT_INVALIDATE`. Render breadcrumbs inline the workaround, emit a final pipe-control write to the request seqno, and interrupt. Non-render flushes use `MI_FLUSH_DW` with optional TLB/BSD invalidation. Batch starts encode secure/non-secure and PPGTT bits, then emit MI batch-buffer start. IRQ helpers route through GT PM IRQ or vector-specific helpers.

## Dependencies
The file depends on intel ring APIs, GT scratch offsets, GPU command macros, GT IRQ/PM IRQ helpers, engine registers, and request status-page state.

## Integration Points
These routines are engine callbacks for Gen6/Gen7/Haswell platforms and connect scheduler requests to the hardware command stream. They also provide ordering guarantees for cache coherency and breadcrumb completion.

## Risks
PIPE_CONTROL workarounds are order-sensitive. TLB invalidation requires post-sync writes. Breadcrumb command lengths and `rq->tail` updates must stay consistent with ring reservation by caller setup. Security/PPGTT batch bits differ for Haswell.

## Test/Build Signals
Build signals include command macro and IRQ helper availability. Runtime pass signals are successful request submission/completion, coherent cache flush behavior, no ring-tail assertion failures, and correct interrupts for Gen6/Gen7 engines.
