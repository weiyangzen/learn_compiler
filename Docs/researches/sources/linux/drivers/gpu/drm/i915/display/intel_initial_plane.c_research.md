# Research: sources/linux/drivers/gpu/drm/i915/display/intel_initial_plane.c

## Purpose
Reconstructs BIOS/programmed primary plane state during driver takeover so active boot framebuffers can be preserved or safely disabled.

## Important APIs and Data Structures
Exports `intel_initial_plane_config()` and `intel_initial_plane_vblank_wait()`. Uses `struct intel_initial_plane_config`, primary `intel_plane_state`, `intel_framebuffer`, `i915_vma`, per-CRTC state, and parent `initial_plane` callbacks: `vblank_wait`, `alloc_obj`, `setup`, and `config_fini`.

## Control Flow
For each active CRTC, `intel_initial_plane_config()` asks display callbacks for the initial plane config, tries `intel_find_initial_plane_obj()`, optionally waits for vblank after fixup, and finalizes temporary config. Object recovery either allocates a new backing object for supported modifiers or reuses another active plane state with the same base address. Failure disables the primary plane noatomically so later state does not reference a visible plane with no framebuffer.

## Dependencies
Depends on parent display interfaces, framebuffer view filling, frontbuffer tracking, plane helpers, CRTC iteration, and display-specific initial plane callbacks.

## Integration Points
Runs during display state readout/takeover. It bridges platform-specific initial FB discovery with generic DRM plane state by filling UAPI source/CRTC rectangles, framebuffer references, hardware state copies, and frontbuffer bits.

## Risks
Unsupported modifiers or failed object allocation can drop the BIOS framebuffer and disable the primary plane. Shared framebuffer reuse relies on matching surface base addresses. The TODO comments call out missing handling for failed config readout and non-page-aligned surface bases.

## Test and Build Signals
Boot and fastboot tests are the primary signal, especially smooth boot handoff, multi-head shared FB, unsupported tiling modifiers, and forced failure paths. Build must cover the parent initial-plane callbacks.
