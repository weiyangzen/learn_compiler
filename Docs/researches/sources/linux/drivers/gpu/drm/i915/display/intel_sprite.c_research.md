# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sprite.c

## Purpose
Implements legacy i915 overlay/sprite plane support for G4x through VLV/CHV era display hardware. The file translates DRM plane state into generation-specific sprite register programming, validates formats/scaling/rotation/source coordinates, computes minimum cdclk requirements, updates plane color/gamma/CSC state, captures plane error state, and creates DRM overlay planes through `intel_sprite_plane_create()`.

## Important APIs/Data Structures
- `intel_sprite_plane_create()` allocates and initializes an `intel_plane` with generation-specific callbacks, formats, modifiers, rotations, zpos, color properties, and cdclk helpers.
- Exported validation/clock helpers: `intel_plane_check_src_coordinates()`, `chv_plane_check_rotation()`, `ivb_plane_min_cdclk()`, `hsw_plane_min_cdclk()`, and `vlv_plane_min_cdclk()`.
- Per-generation callback families cover `update_noarm`, `update_arm`, `disable_arm`, `capture_error`, `get_hw_state`, and `check_plane` for VLV/CHV, IVB/HSW/BDW, and G4x/ILK/SNB register layouts.
- Static format tables (`g4x_sprite_formats`, `snb_sprite_formats`, `vlv_sprite_formats`, `chv_pipe_b_sprite_formats`) define the DRM fourcc exposure for each platform family.
- Register field construction functions (`vlv_sprite_ctl()`, `ivb_sprite_ctl()`, `g4x_sprite_ctl()`) map framebuffer format, color encoding/range, tiling, rotation, and colorkey flags to hardware control bits.

## Control Flow
Plane creation selects one of three hardware families. VLV/CHV uses `SP*` registers and no scaling; IVB+ uses `SPR*` registers with IVB scaling support; older G4x/ILK/SNB uses `DVS*` registers and broader scaling checks on pre-IVB parts. The selected callbacks are stored in `intel_plane`, then DRM plane initialization publishes formats/modifiers and properties.

Atomic plane checking first clips and validates surface layout via shared i9xx/intel plane helpers. Visible planes then run source-coordinate validation and generation-specific scaling/rotation limits before caching the final control word in `plane_state->ctl`. During commit, non-arming registers such as stride, position, size, and scale are written before arming state. The arm path writes colorkey, offsets, control, and finally surface registers so enabling is as atomic as the hardware permits. Disable clears control/scale and writes the surface register to latch the change.

## Dependencies
- DRM core helpers for plane update/disable, fourcc formats, rectangles, rotation, color properties, and blend/atomic state handling.
- Local display modules: `i9xx_plane.h`, `intel_de.h`, `intel_fb.h`, `intel_frontbuffer.h`, `intel_plane.h`, and `intel_display_types.h`.
- Register definitions from `intel_sprite_regs.h`.
- Platform, power-domain, and scanout restrictions from `intel_display` runtime/platform fields.

## Integration Points
- Created planes are registered with DRM as `DRM_PLANE_TYPE_OVERLAY` and later driven by the i915 atomic modeset path through `intel_plane` callbacks.
- `intel_sprite_uapi.c` can alter `intel_plane_state.ckey`; this file consumes those colorkey flags during control register construction and key register writes.
- Frontbuffer tracking uses `INTEL_FRONTBUFFER(pipe, plane->id)`.
- Cdclk selection code can call the exported min-cdclk helpers to account for active planes, bytes per pixel, scaling, and hardware generation.
- Error capture feeds i915 display error-state reporting through `struct intel_plane_error`.

## Risks
- Register layouts differ sharply by generation; using the wrong callback or register macro can corrupt unrelated planes or pipes.
- Color-key ownership is subtle because destination/source key bits differ across pre-SKL sprite hardware and SKL+ primary-plane behavior in the UAPI layer.
- Several gamma, CLRC, and CSC registers are noted as single-buffered, so mid-frame writes can create visible artifacts.
- Scaling limits depend on source size, stride, interlace, tile offsets, and cdclk math; missing one constraint can produce underruns or invalid hardware fetches.
- CHV pipe B has special formats, CSC, and reflection support, including the rotate-plus-reflect prohibition.

## Test/Build Signals
- Build failures typically appear as missing register macros, callback prototype mismatches, or absent DRM format/modifier definitions.
- Runtime signals include `drm_dbg_kms()` validation messages for source/scaling/stride failures, underrun reports when cdclk is too low, and error-state dumps showing `ctl`, `surf`, or `surflive`.
- Useful behavioral coverage includes atomic plane enable/disable, scaling on G4x/IVB, YUV color-range/encoding paths, colorkey ioctls, CHV pipe B reflection, tiled and linear modifiers, and suspend/resume hardware state readout.
