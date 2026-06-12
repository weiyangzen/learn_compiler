# Research: sources/linux/drivers/gpu/drm/i915/display/intel_plane.c

## Purpose
`intel_plane.c` provides shared i915 display-plane infrastructure used by primary, sprite/universal, and cursor plane implementations. It owns Intel plane state allocation/copy/destruction, common atomic validation, plane visibility bookkeeping, framebuffer preparation/cleanup, no-arm/arm update dispatch, async-flip dispatch, planar YUV plane linking, panic scanout support, and expansion of atomic state to include planes affected by joiner or CDCLK constraints.

## Important APIs and Data Structures
- `intel_plane_alloc()`, `intel_plane_free()`, `intel_plane_destroy()`, `intel_plane_duplicate_state()`, and `intel_plane_destroy_state()` manage `struct intel_plane` and `struct intel_plane_state` lifetime.
- `intel_plane_copy_uapi_to_hw_state()` and `intel_plane_copy_hw_state()` translate DRM UAPI state into the hardware snapshot kept in `plane_state->hw`.
- `intel_plane_atomic_check()`, `intel_plane_atomic_check_with_state()`, `intel_plane_check_clipping()`, and `intel_plane_check_src_coordinates()` provide shared atomic validation and coordinate normalization.
- `intel_plane_update_noarm()`, `intel_plane_update_arm()`, `intel_plane_disable_arm()`, `intel_plane_async_flip()`, `intel_crtc_planes_update_noarm()`, and `intel_crtc_planes_update_arm()` dispatch to per-plane function pointers.
- `intel_plane_pixel_rate()`, `intel_plane_data_rate()`, and the relative data-rate helper feed watermark, bandwidth, and CDCLK calculations.
- `intel_plane_helper_add()` installs DRM helper callbacks for prepare/cleanup and, for primary planes, panic scanout hooks.
- Key state fields include `enabled_planes`, `active_planes`, `scaled_planes`, `nv12_planes`, `c8_planes`, `async_flip_planes`, `update_planes`, per-plane data-rate arrays, `plane_min_cdclk`, `planar_linked_plane`, `is_y_plane`, `ggtt_vma`, and `dpt_vma`.

## Control Flow
Plane allocation creates both the plane object and its initial Intel plane state, resets the embedded DRM plane state, and installs it as `plane->base.state`. Atomic checking starts by adding affected planes for joined pipes, then each new plane state is copied from the primary UAPI state into the pipe-local hardware state. The per-plane `check_plane` hook performs hardware-specific validation, while this file updates CRTC masks, data rates, scaled/NV12/C8 flags, async-flip flags, frontbuffer bits, CxSR requirements, and minimum CDCLK inputs.

For commits, no-arm updates write registers that do not latch the plane change, unless the CRTC is doing an async flip. Arm updates are ordered differently by platform: SKL+ uses DDB-overlap tracking to pick a safe update order, while older platforms iterate the atomic state directly. Visible planes, and special NV12 Y planes, use update callbacks; invisible planes use disable callbacks.

Framebuffer preparation pins the new framebuffer, attaches GEM fencing through DRM helpers, boosts display RPS for interactive flips, and may add a reservation fence to the old framebuffer when a modeset retires GPU waits. Cleanup reverses the RPS marker and unpins the old framebuffer. Panic support exposes scanout buffers for primary planes, handles fbdev mappings specially, computes tiled offsets for DPT scanout, disables tiling when possible, and forces PSR2 full updates before panic rendering.

NV12 handling on display version 11+ assigns a free hardware Y plane for each visible semiplanar UV plane, copies the UV plane hardware state into the Y plane, and records cross-links so later checks and commits update both planes. Joiner handling repeatedly pulls planes from all joined pipes until planar links are stable across the joined pipe set.

## Dependencies
The file depends on DRM atomic, blend, damage, GEM, FourCC, cache flush, panic, and helper APIs. i915 dependencies include display type definitions, framebuffer pinning, framebuffer mapping, CDCLK, cursor unpin work, color pipeline objects, frontbuffer/FBC/RPS/PSR helpers, parent panic helpers, scaler helpers, watermark DDB helpers, and platform register definitions from `i9xx_plane_regs.h`.

## Integration Points
- Hardware-specific plane files install the function pointers consumed here: `check_plane`, `update_noarm`, `update_arm`, `disable_arm`, `async_flip`, `can_async_flip`, `min_cdclk`, `disable_tiling`, and related callbacks.
- The DRM atomic framework calls the helper callbacks to prepare and clean up framebuffers.
- CRTC commit code calls the no-arm and arm update helpers around vblank/DSB sequencing.
- Watermark, bandwidth, and CDCLK code consume the active-plane masks, data rates, DDB-safe order, and minimum-CDCLK arrays computed here.
- Color pipeline atomic state feeds plane color blobs and sets `plane_color_changed` on the CRTC state.
- Panic and fbdev code use the primary-plane scanout buffer and panic flush helpers.

## Risks
Plane state has both UAPI and hardware copies; missing a reference transfer or copying from the wrong joiner primary/secondary state can leak framebuffers or program the wrong pipe. NV12 Y-plane linking mutates otherwise inactive plane state, so affected-plane expansion must remain in sync with linking rules. SKL+ plane arm ordering relies on DDB overlap checks; changing update masks or DDB state can create transient underruns. Source-coordinate rounding and subsampling rules are platform- and modifier-sensitive, especially for rotated RGB565, semiplanar formats, and CCS. Panic scanout assumes 32bpp for tiled DPT paths and cannot support every modifier. CxSR and async-flip decisions are workaround-driven and generation-specific.

## Test and Build Signals
Build coverage should include i915 display with DRM atomic helpers, panic support, cursor work, and plane helper callbacks. Runtime signals include DRM atomic debug messages for failed plane checks, invalid scaling, invalid source alignment, CxSR changes, NV12 Y-plane assignment, and panic scanout failures. Useful validation covers plane enable/disable, clipping, scaling, rotation, semiplanar NV12/P0xx, C8, cursor unpin-after-vblank, async flips, joined pipes, SKL+ DDB transitions, framebuffer pin/unpin failure paths, PSR2 selective fetch panic updates, and boot/fbdev scanout.
