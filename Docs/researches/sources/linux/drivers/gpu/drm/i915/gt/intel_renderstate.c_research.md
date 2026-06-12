# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_renderstate.c

## Purpose
`intel_renderstate.c` prepares and emits generation-specific null render-state batches for render engines on Gen6-Gen9. It relocates static batch data into a GGTT-pinned object, appends auxiliary commands when needed, submits the batch, and cleans up the pinned resources.

## Important APIs/Data Structures
- `intel_renderstate_init()` allocates, pins, and fills `struct intel_renderstate`.
- `intel_renderstate_emit()` emits the main and auxiliary batch buffers into a request.
- `intel_renderstate_fini()` unpins and releases the render-state VMA/context.
- `render_state_get_rodata()` selects `gen6_null_state` through `gen9_null_state`.
- `struct intel_renderstate` stores WW context, rodata pointer, VMA, batch offsets, and auxiliary batch bounds.

## Control Flow
Initialization selects render-state rodata only for render-class engines and supported generations. If rodata exists, it allocates a one-page internal object, creates a GGTT VMA, pins the target context with WW retry handling, locks and pins the VMA globally, and calls `render_state_setup()`. Setup maps the object, copies rodata commands, resolves relocations to the VMA GGTT address, pads to cacheline alignment, optionally appends pooled-EU media-pool commands, appends batch end, flushes the map, and records offsets/sizes. Emit marks the VMA active and submits the main batch securely, then submits the auxiliary batch if non-trivial. Fini unpins/closes/releases everything.

## Dependencies
The file depends on GEM internal object creation, GGTT VMA pinning, WW locking, `intel_context` pinning, request emission, engine `emit_bb_start`, GPU command definitions, and generation-specific render-state rodata objects declared in the header.

## Integration Points
Render engine initialization or context setup paths call this before workloads that require null state. It integrates with GGTT address management, request submission, and static generated render-state data.

## Risks
Relocation handling must match rodata layout and 32/64-bit relocation capabilities. The batch must fit within one page and obey alignment/length requirements. WW locking paths must release context/VMA state on `-EDEADLK` backoff. Unsupported engines should return success with no VMA, not fail.

## Test/Build Signals
Build requires the generated `gen*_null_state` symbols. Runtime signals include successful secure batch emission on Gen6-Gen9 render engines and no relocation count errors. Failures often appear as render init errors or GPU hangs during early render workloads.
