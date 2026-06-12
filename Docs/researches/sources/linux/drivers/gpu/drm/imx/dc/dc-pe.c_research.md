# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-pe.c

## Purpose
This file implements the Pixel Engine component wrapper, collecting pixel-engine child blocks, managing its AXI clock, and initializing pixel-engine submodules on runtime resume.

## Important APIs/Data Structures
- `struct dc_pe` from `dc-pe.h` stores device, AXI clock, constant frames, external destinations, fetch units, and layer blends.
- `dc_pe_post_bind()` copies child component pointers from `dc_drm_device` into `dc_pe` after all components bind.
- Runtime PM callbacks enable/disable the AXI clock and initialize child blocks.

## Control Flow
Probe populates child platform devices and registers a component. Bind allocates `dc_pe`, obtains the AXI clock, enables runtime PM, and stores the pointer in `dc_drm_device`. Post-bind wires child arrays. Runtime resume enables AXI clock, initializes all constant frames, external destinations, fetch units, and layer blends; runtime suspend disables the clock.

## Dependencies
- Linux component, clocks, OF platform population, platform devices, and runtime PM.
- Local driver, fetch-unit, and pixel-engine headers.

## Integration Points
- CRTC atomic begin/resume requests pixel-engine runtime PM before display activation.
- Plane programming uses child resources wired under `dc_pe`.
- Master bind calls `dc_pe_post_bind()` after component binding.

## Risks
- Runtime resume assumes every child pointer is non-NULL; incomplete component binding can crash.
- Clock enable failure aborts child initialization but callers must handle PM errors correctly.
- Child init order is fixed and may matter for hardware shadow state.

## Test/Build Signals
- Probe/bind failures expose missing clock or PM setup.
- CRTC enable path logs pixel-engine runtime PM failures.
