# Research: sources/linux/drivers/gpu/drm/i915/i915_irq.h

## Purpose
This header declares i915 interrupt lifecycle APIs and shared low-level interrupt register helpers.

## Important APIs and Data Structures
It declares top-level IRQ functions (`intel_irq_init`, `intel_irq_install`, suspend/resume, synchronization), several GT/RPS interrupt helper declarations, and gen2-style register helper functions. It includes `i915_reg_defs.h` for `i915_reg_t` and the IRQ/error register bundle types.

## Control Flow
There is no runtime control flow in the header. It establishes the callable surface used by driver load, power management, display, and GT code.

## Dependencies
The header depends on Linux time/type headers, i915 register definitions, and forward declarations for DRM, display, CRTC, encoder, and uncore objects.

## Integration Points
`i915_irq.c` implements the top-level functions. Other i915 submodules use the declarations to enable/disable GT and RPS interrupt sources or synchronize against IRQ handlers.

## Risks
Some declarations in this header are implemented outside the listed `i915_irq.c` file, so changing signatures requires coordinated edits across GT/display interrupt code. Exposing low-level helpers also makes ordering mistakes possible if callers bypass top-level reset/postinstall flows.

## Test/Build Signals
Successful compilation across all i915 interrupt users is the key build signal. Runtime testing follows the implementation paths in `i915_irq.c` and the external GT/RPS helpers declared here.
