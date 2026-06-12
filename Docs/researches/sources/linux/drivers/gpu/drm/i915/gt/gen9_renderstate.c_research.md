# Research: sources/linux/drivers/gpu/drm/i915/gt/gen9_renderstate.c

## Purpose
This generated file embeds the gen9 render "null state" batch and relocation table used by i915 render-state setup.

## Important APIs/Data Structures
- `gen9_null_state_relocs[]` contains relocation dword offsets for addresses embedded in the command/state blob.
- `gen9_null_state_batch[]` is the generated gen9 command and state image.
- `RO_RENDERSTATE(9)` exposes the arrays to the render-state framework.

## Control Flow
The file contributes static data only. The render-state framework selects the gen9 data, patches relocations, and uses the batch/state image during render engine initialization or context setup.

## Dependencies
- Includes `intel_renderstate.h`.
- Encoded dwords depend on gen9 render command layouts and the recorded intel-gpu-tools generator version.

## Integration Points
- Used by render-state upload code for gen9 platforms.
- Pairs with engine/context setup that expects a valid default render state for render-class work.
- Structured similarly to the gen8 render-state blob, but with gen9-specific offsets and command values.

## Risks
- Relocation offsets and blob layout must remain synchronized.
- Generated data has minimal source-level readability, so accidental edits are high risk.
- Platform drift or using a mismatched generator can produce hard-to-debug GPU hangs.

## Test/Build Signals
- Build validates symbols through `RO_RENDERSTATE(9)`.
- Practical validation comes from render initialization, IGT render tests, and GPU hang detection.
- The generator comment is the key maintenance signal for provenance.
