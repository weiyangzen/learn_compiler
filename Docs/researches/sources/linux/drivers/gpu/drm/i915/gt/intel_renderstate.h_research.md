# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_renderstate.h

## Purpose
`intel_renderstate.h` defines the null render-state rodata format and the lifecycle API for preparing/emitting render-state batches.

## Important APIs/Data Structures
- `struct intel_renderstate_rodata` describes relocation offsets, batch data, and batch item count.
- `RO_RENDERSTATE(_g)` builds extern-compatible generation-specific rodata definitions.
- Extern rodata declarations cover Gen6, Gen7, Gen8, and Gen9 null state.
- `struct intel_renderstate` owns the WW context, selected rodata, VMA, and main/auxiliary batch offsets and sizes.
- Public functions are `intel_renderstate_init()`, `intel_renderstate_emit()`, and `intel_renderstate_fini()`.

## Control Flow
Callers initialize render state for a context, emit it into an `i915_request` if the target engine has supported rodata, then call fini to unpin and release resources. A NULL `vma` means there is no render-state batch needed.

## Dependencies
The header includes GEM and WW context headers, Linux types, and forward-declares request/context/VMA structures. It relies on generated rodata arrays being provided by separate compilation units.

## Integration Points
`intel_renderstate.c` implements the API. Render context setup/submission code uses the struct as a temporary operation object around request emission. The static rodata links this API to generation-specific null-state generators.

## Risks
The rodata format assumes relocation arrays are terminated and batch sizes are accurate. Callers must pair init/fini even when emit fails after resources are pinned. The header exposes offsets as raw `u32`, so generated batch sizes must stay within GGTT addressability assumptions.

## Test/Build Signals
Build validates availability of rodata symbols and request/context types. Runtime signals include successful null-state emission and no leaked pinned render-state VMAs.
