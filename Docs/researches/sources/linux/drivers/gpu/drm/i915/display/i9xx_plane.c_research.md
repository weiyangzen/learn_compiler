# Research: sources/linux/drivers/gpu/drm/i915/display/i9xx_plane.c

## Purpose
This file implements legacy Intel primary plane support for i8xx/i9xx through Broadwell-era display paths covered by the i9xx plane register model. It defines supported formats/modifiers, validates primary plane surfaces, programs plane registers during atomic updates, handles async flips and flip-done interrupts, creates primary plane objects, reads initial firmware plane state, and fixes up boot framebuffer relocation.

## Important APIs and Data Structures
- `intel_primary_plane_create(struct intel_display *display, enum pipe pipe)` allocates and initializes a primary `struct intel_plane`.
- `i9xx_check_plane_surface(struct intel_plane_state *plane_state)` computes GTT view state, source offsets, alignment, and hardware limits.
- `i965_plane_max_stride()` and `vlv_plane_min_alignment()` are exported helpers declared in `i9xx_plane.h`.
- `i965_plane_surf_offset()` returns the precomputed aligned surface offset for gen4+ style planes.
- `i9xx_get_initial_plane_config()` reads BIOS/firmware-programmed plane state into `struct intel_initial_plane_config`.
- `i9xx_fixup_initial_plane_config()` updates the live surface register if the framebuffer base moved.
- Static format arrays define exposed DRM formats for i8xx, i965+, IVB, and VLV/CHV.
- `drm_plane_funcs` instances select gen4+ versus i8xx modifier validation.

## Control Flow
- Format modifier checks first ask `intel_fb_plane_supports_modifier()` and then allow only linear or X-tiled modifiers for supported formats.
- `i9xx_plane_check()` validates CHV rotation, clipping/windowing, surface placement, visible source coordinates, and computes the final `plane_state->ctl`.
- `i9xx_check_plane_surface()` computes GTT offsets, handles framebuffer offsets, enforces 64bpp width limits, adjusts X-tiled offsets until scanout fits within mapping stride, rewrites source coordinates, applies rotation/reflection coordinate adjustments, and stores final view coordinates.
- Update programming is split into no-arm and arm phases: no-arm writes stride and old pre-g4x position/size; arm writes offsets, control, and surface/address registers.
- Disable programming preserves pipe gamma/CSC bits in `DSPCNTR` and writes a zero surface/address to arm the disable.
- Async flips either rewrite `DSPCNTR` plus `DSPSURF` on g4x-style hardware or `DSPAADDR_VLV` on VLV/CHV, with per-platform flip-done IRQ enable/disable callbacks.
- `intel_primary_plane_create()` chooses plane-to-pipe mapping, FBC association, formats, max stride, min alignment, min CDCLK, update callbacks, readout/error callbacks, async flip hooks, modifiers, rotation property, zpos, and helper registration.
- `i9xx_get_initial_plane_config()` reads the active plane register state, derives modifier/rotation/format, reads base and stride, uses `PIPESRC` for dimensions, computes size, and returns an allocated `intel_framebuffer`.
- `i9xx_fixup_initial_plane_config()` writes the current plane state's surface register when takeover moved the scanout base.

## Dependencies
- Uses DRM atomic helper, blend, FourCC, and logging headers.
- Depends on `i9xx_plane_regs.h` for register addresses and bit definitions.
- Integrates with i915 atomic, MMIO, display IRQ, display registers, display types, framebuffer, FBC, frontbuffer, generic plane, and sprite helpers.
- Uses platform predicates and fields from `struct intel_display`, `struct intel_plane`, `struct intel_plane_state`, and `struct intel_crtc_state`.

## Integration Points
- Plane objects created here become the DRM primary planes for older display pipes.
- Atomic modeset paths call the assigned `check_plane`, update, disable, min-CDCLK, and async flip callbacks.
- FBC registers planes through `intel_fbc_add_plane()` and `i9xx_plane_fbc()`.
- Frontbuffer tracking uses `INTEL_FRONTBUFFER(pipe, PLANE_PRIMARY)`.
- Initial plane readout feeds boot framebuffer takeover and state reconstruction.
- Error capture callbacks feed display error-state reporting.

## Risks
- Hardware behavior varies heavily by generation; conditionals for GMCH, G4x, ILK/SNB/IVB, HSW/BDW, VLV, and CHV are easy to disturb.
- X-tiled offset adjustment protects against stride wrap/underrun behavior on several generations; changing it can create scanout corruption.
- Async flip support is limited to X-tiled modifiers and requires platform-specific IRQ plumbing.
- Primary plane mapping can intentionally differ from pipe on gen2/3 FBC/LVDS systems, so assuming `plane->i9xx_plane == pipe` is unsafe.
- Initial plane readout warns on nonzero offsets and assumes the active firmware plane maps cleanly to known formats/modifiers.
- Alignment and stride limits encode undocumented or workaround-driven constraints.

## Test and Build Signals
- Build validation is i915 display compilation with primary plane support.
- Runtime debug output reports invalid 64bpp widths, X-tiling offset failures, framebuffer allocation failures, and initial plane readout details.
- Validation should include atomic modesets on linear and X-tiled framebuffers, rotations, CHV reflection, async flips, FBC-enabled configurations, and boot framebuffer takeover.
- Platform-specific tests should cover gen2/3 windowing, gen4 tiling, G4x/VLV/CHV async paths, and HSW/BDW offset programming.
