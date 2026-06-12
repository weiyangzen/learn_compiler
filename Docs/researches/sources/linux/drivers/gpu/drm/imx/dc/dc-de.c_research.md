# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-de.c

## Purpose
This file implements the Display Engine component wrapper for i.MX8 DC, binding display-engine top registers, IRQs, and child frame generator/timing controller references.

## Important APIs/Data Structures
- `struct dc_de` from `dc-de.h` stores top regmap, frame generator, timing controller, and IRQ numbers.
- `dc_de_post_bind()` links `dc_de` instances with `dc_fg` and `dc_tc` child components.
- `dc_de_runtime_resume()` initializes display engine polarity, frame generator, and timing controller.
- Register `POLARITYCTRL` controls display-engine configuration polarity.

## Control Flow
Probe populates child platform devices and registers a component. Bind maps the top resource, creates a regmap, obtains shadow-load/frame-complete/sequence-complete IRQs, enables runtime PM, derives display index from resource base, and stores the instance in `dc_drm_device`. Post-bind fills child pointers. Runtime resume programs initial hardware state.

## Dependencies
- Linux component, platform, OF population, regmap, and runtime PM frameworks.
- `dc-drv.h` for aggregate storage and ID lookup.
- `dc-de.h` for child block APIs.

## Integration Points
- CRTC code uses `dc_de` IRQs and frame generator pointer for enable/disable/vblank control.
- KMS bridge lookup uses the timing controller device node under the display engine.
- Master bind calls `dc_de_post_bind()` after all components bind.

## Risks
- Resource-base ID mapping must match SoC device tree resources.
- Runtime resume assumes child `fg` and `tc` pointers were assigned by post-bind.
- Missing IRQ names prevent the display engine component from binding.

## Test/Build Signals
- Component bind failures identify MMIO, IRQ, PM, or ID issues.
- Runtime resume and display enable paths validate register initialization.
