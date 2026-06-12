# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-ed.c

## Purpose
This file implements the External Destination component, which selects a pixel-engine input, triggers synchronization, and provides shadow-load IRQs for content and safety streams.

## Important APIs/Data Structures
- `struct dc_ed` from `dc-pe.h` stores device, PEC/config regmaps, and shadow-load IRQ.
- Public APIs: `dc_ed_pec_src_sel()`, `dc_ed_pec_sync_trigger()`, and `dc_ed_init()`.
- Source-selection table accepts constant frames and layer blends.
- Register sets cover PEC static/dynamic/trigger controls and config controls.

## Control Flow
Probe registers a component. Bind maps PEC and config resources, creates regmaps, obtains the shadow-load IRQ, derives instance ID, and stores the component in content or safety arrays. Initialization powers the block, enables shadowing, configures single sync mode, resets divider, uses external kick mode, disables perfcount and gamma, and clears source selection.

## Dependencies
- Linux component, platform, regmap, and module infrastructure.
- `dc-drv.h` for aggregate device and ID lookup.
- `dc-pe.h` for `struct dc_ed`, link IDs, and `SHDEN`.

## Integration Points
- CRTC enable/flush triggers `dc_ed_pec_sync_trigger()` and waits for ED shadow-load IRQ completions.
- Plane updates set content ED source to a layer blend; plane disable restores constant frame source.
- Safety stream ED is configured during CRTC enable.

## Risks
- Invalid source selections are silently ignored by `dc_ed_pec_src_sel()`.
- Correct IRQ names and resource base addresses are required for binding.
- Runtime initialization is called from pixel-engine resume, so all ED pointers must be populated.

## Test/Build Signals
- Bind failures indicate resource, regmap, IRQ, or ID issues.
- Atomic CRTC enable/flush exposes shadow-load timeout problems.
