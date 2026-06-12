# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dpt.h

## Purpose
`intel_dpt.h` is the small public interface for DPT display support. It exposes configuration and power-management restore hooks to the rest of the i915 display stack.

## Important APIs/data structures
The header forward-declares `struct intel_crtc` and `struct intel_display`. It declares `intel_dpt_configure(struct intel_crtc *crtc)`, `intel_dpt_suspend(struct intel_display *display)`, and `intel_dpt_resume(struct intel_display *display)`.

## Control flow
Callers use `intel_dpt_configure()` during CRTC or plane setup to apply platform chicken-bit policy for DPT. System suspend calls `intel_dpt_suspend()` before GGTT mappings are suspended. System resume calls `intel_dpt_resume()` after GGTT mappings have been restored.

## Dependencies
The header is intentionally dependency-light and contains only forward declarations. Its implementation depends on display registers, framebuffer lists, and parent DPT callbacks.

## Integration points
The declarations are consumed by display initialization, suspend/resume, and plane/framebuffer code that needs DPT behavior without depending directly on parent DPT internals.

## Risks
Because the header carries no inline guards for display generation or DPT availability, callers must rely on implementation-side checks and correct ordering. Misordered suspend/resume users can corrupt display page table programming.

## Test/build signals
Build failures would reveal signature drift between users and `intel_dpt.c`. Runtime validation comes from DPT framebuffer scanout surviving suspend/resume and generation-specific DPT enablement matching module parameter state.
