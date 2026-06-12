# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cursor.c

## Purpose
This file implements i915 cursor plane support across legacy i845/i865 hardware and the newer i9xx-style cursor registers. It validates cursor plane state, computes surface offsets and position registers, handles fast legacy cursor updates, programs cursor watermarks and selective-fetch registers, captures error state, and creates/configures DRM cursor planes.

## Important APIs and Data Structures
- Public entry points are `intel_cursor_plane_create()`, `intel_cursor_unpin_work()`, and `intel_cursor_mode_config_init()`.
- `intel_cursor_plane_funcs` wires DRM plane operations to `intel_legacy_cursor_update()`, atomic helpers, destroy/duplicate/destroy-state helpers, and format-modifier checks.
- The only advertised cursor format is `DRM_FORMAT_ARGB8888`; supported modifiers come from `intel_fb_plane_get_modifiers()`.
- Important state objects include `struct intel_plane`, `struct intel_plane_state`, `struct intel_crtc_state`, `struct drm_framebuffer`, `struct intel_dsb`, `struct skl_pipe_wm`, and `struct skl_ddb_entry`.
- Cached cursor hardware fields live under `plane->cursor.base`, `plane->cursor.size`, and `plane->cursor.cntl` to avoid unnecessary full reprogramming.

## Control Flow
- Atomic validation flows through `i845_check_cursor()` or `i9xx_check_cursor()`, both calling the common `intel_check_cursor()` to reject tiled framebuffers, clip without scaling, translate final coordinates to pipe space, compute GTT/surface offset, and validate source coordinates.
- i845/i865 validation accepts aligned widths and hardware-specific strides; i9xx validation restricts cursors to 64/128/256 widths, usually square dimensions, linear stride equal to width times bytes-per-pixel, and blocks a Cherryview pipe C left-edge underrun hazard.
- Cursor register programming uses `i845_cursor_update_arm()` on old desktop chipsets and `i9xx_cursor_update_arm()` elsewhere. The i9xx path also writes Skylake+ watermarks/DDB state and PSR2 selective-fetch cursor controls before arming with `CURBASE`.
- `intel_legacy_cursor_update()` tries a fast path when the CRTC is active, not modesetting/fastsetting/joined, the old commit is idle, and only framebuffer/position changed. It duplicates plane/CRTC state, runs check and pinning, updates frontbuffer tracking, evades vblank with PSR locked, arms hardware with interrupts disabled, and schedules old FB unpin after the next vblank when needed.
- If fast-path preconditions fail, cursor updates fall back to `drm_atomic_helper_update_plane()`.
- `intel_cursor_plane_create()` allocates an i915 plane, assigns platform-specific callbacks and alignment rules, initializes the DRM universal cursor plane, attaches rotation, size-hint, zpos, damage-clip, and helper properties, then returns the plane or an error pointer.

## Dependencies
- Uses DRM atomic helper, plane, damage, fourcc, vblank-work, blending, and debug APIs.
- Depends on i915 helpers for atomic state, display register writes, framebuffer pinning/modifiers, frontbuffer tracking, plane checks, PSR locking, vblank evasion, display workarounds, and Skylake watermarks.
- Uses register definitions from `intel_cursor_regs.h`, including cursor control/base/position/size/FBC/selective-fetch/watermark/DDB registers.

## Integration Points
- The DRM core invokes the plane funcs for legacy cursor updates, disable, destroy, state duplication/destruction, and modifier queries.
- i915 plane infrastructure calls the assigned `check_plane`, `update_arm`, `disable_arm`, `get_hw_state`, `capture_error`, `surf_offset`, alignment, and stride callbacks.
- PSR2 selective fetch interacts through `SEL_FETCH_CUR_CTL`, `CURPOS_ERLY_TPT`, `psr2_sel_fetch_area`, and `enable_psr2_su_region_et`.
- Watermark/DDB programming integrates cursor state with the Skylake+ memory watermark model.
- Frontbuffer and vblank work integration prevents unpinning a cursor FB before hardware has stopped scanning it out.

## Risks
- Cursor hardware has generation-specific arming rules; changing register order can cause missed movement, stale shape, or update cancellation.
- The fast path avoids full atomic commit machinery and manually swaps only plane state plus CRTC `active_planes`, so concurrency with commits and page flips is a central correctness risk.
- Incorrect old-FB unpin scheduling can lead to use-after-scanout or leaked pins.
- Size/stride/alignment rules differ sharply between i845, i830/i85x, i9xx, IVB+ FBC, and VTD workaround platforms.
- PSR2 selective-fetch paths include workarounds and early-transport coordinate math, making negative positions and empty update regions sensitive.

## Test and Build Signals
- Build signal is successful compilation against DRM atomic/vblank helpers and i915 plane callback signatures.
- Cursor validation tests should cover fb-less disable, linear ARGB8888 cursors, rejected tiled cursors, invalid strides, unsupported dimensions, rotations, negative coordinates, and Cherryview pipe C straddling.
- Runtime checks should exercise both slow atomic updates and the legacy fast path, including FB changes that require deferred unpin.
- Platform coverage should include i845/i865-style cursors, i9xx-style cursors, Skylake+ watermark programming, PSR2 selective fetch, and DISPLAY_VER >= 12 damage clips.
