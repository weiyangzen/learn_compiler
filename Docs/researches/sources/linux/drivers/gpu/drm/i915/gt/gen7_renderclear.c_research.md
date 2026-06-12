# Research: sources/linux/drivers/gpu/drm/i915/gt/gen7_renderclear.c

## Purpose
This file builds a Gen7/Haswell batch buffer that clears residual general-purpose register state by running a small media pipeline kernel across hardware threads.

## Important APIs/Data Structures
Important structures are `struct cb_kernel`, `struct batch_chunk`, and `struct batch_vals`. The main exported function is `gen7_setup_clear_gpr_bb()`. Helpers include `batch_get_defaults()`, `batch_init()`, `batch_alloc_items()`, `batch_alloc_bytes()`, `gen7_fill_surface_state()`, `gen7_fill_binding_table()`, `gen7_fill_kernel()`, `gen7_fill_interface_descriptor()`, `gen7_emit_state_base_address()`, `gen7_emit_vfe_state()`, `gen7_emit_interface_descriptor_load()`, `gen7_emit_media_object()`, `gen7_emit_pipeline_flush()`, `gen7_emit_pipeline_invalidate()`, and `emit_batch()`.

## Control Flow
`gen7_setup_clear_gpr_bb()` first computes the required batch size when called with a NULL VMA. With a VMA, it maps the object WC, zeroes the batch area, and calls `emit_batch()`. Batch emission divides the object into command and state chunks, uploads kernel/state data, emits flush and invalidate sequences, resets selected cache-mode registers, selects the media pipeline, sets state base addresses, loads VFE/interface descriptor state, emits one media object per primitive/thread group, and ends the batch.

## Dependencies
The file depends on Gen7 GPU command/register definitions, `intel_renderstate.h`-related kernel blobs included through `gt/intel_clear_kernel.h`, GEM object WC mapping and flush APIs, VMA offsets, and platform predicates for Ivy Bridge, Valleyview, and Haswell.

## Integration Points
It integrates with render-context sanitization by producing a reusable batch buffer that can be submitted on Gen7-class render engines. The header exposes only the setup function.

## Risks
Batch chunk allocation uses fixed size and alignment calculations; underestimating state size could overrun the VMA. Hardware command ordering around flush/invalidate and cache-mode register writes is platform-sensitive. Kernel selection differs between Ivy Bridge and Haswell.

## Test/Build Signals
Build signals include clear-kernel data and Gen7 command macros resolving. Runtime pass signals are a positive size query, successful VMA batch setup, no `GEM_BUG_ON()` size/alignment failures, and successful execution of the clear batch without render hangs.
