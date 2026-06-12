# Research: sources/linux/drivers/gpu/drm/i915/display/skl_universal_plane.c

## Purpose

This file implements Skylake-and-newer i915 universal display planes. It covers plane format tables, hardware format encoding/decoding, plane capability selection, atomic validation, surface offset calculation, update/disable register programming, selective fetch support, async flip support, FBC integration, and initial framebuffer readout/fixup.

The code is display-generation aware: Gen9/SKL style planes, GLK/CNL additions, ICL+ HDR/SDR/Y-plane split behavior, TGL+ selective fetch and CCS modes, ADL-P workarounds, and Xe3+ DDB auto-minimum programming all alter the callbacks and register values assigned to each `intel_plane`.

## Important APIs/Data Structures

- Public entry points exported through `skl_universal_plane.h`:
  - `skl_universal_plane_create()` allocates and registers an `intel_plane` with DRM.
  - `skl_get_initial_plane_config()` reconstructs the boot-time primary plane framebuffer from hardware registers.
  - `skl_fixup_initial_plane_config()` rewrites `PLANE_SURF` if the initial framebuffer moved in GGTT.
  - `skl_format_to_fourcc()` maps `PLANE_CTL_FORMAT_*` bits plus ordering/alpha flags to DRM FourCC formats.
  - `skl_calc_main_surface_offset()` computes aligned display surface offsets and viewport-relative x/y.
  - `icl_link_nv12_planes()` links ICL+ UV and Y planes for semiplanar formats.
  - `icl_is_nv12_y_plane()`, `icl_hdr_plane_mask()`, `icl_is_hdr_plane()`, and `skl_plane_aux_dist()` expose plane classification and AUX-distance logic.
- Main state objects are `struct intel_plane`, `struct intel_plane_state`, `struct intel_crtc_state`, `struct drm_framebuffer`, `struct skl_wm_level`, and `struct skl_ddb_entry`.
- Static format arrays (`skl_plane_formats`, `skl_planar_formats`, `glk_planar_formats`, `icl_sdr_y_plane_formats`, `icl_sdr_uv_plane_formats`, `icl_hdr_plane_formats`) define the advertised DRM formats for each plane class.
- DRM plane function tables (`skl_plane_funcs`, `icl_plane_funcs`, `tgl_plane_funcs`) select generation-specific `format_mod_supported` checks while sharing atomic helper update/disable and i915 state helpers.
- Per-plane callback fields set in `skl_universal_plane_create()` include `check_plane`, `update_noarm`, `update_arm`, `disable_arm`, `capture_error`, `get_hw_state`, `surf_offset`, min/max width/height, min cdclk, min alignment, max stride, async-flip hooks, and tiling-disable hooks.

## Control Flow

Plane creation starts in `skl_universal_plane_create()`. It allocates an `intel_plane`, assigns pipe/plane IDs and frontbuffer bits, registers the plane with FBC, selects size/cdclk/alignment/stride callbacks by `DISPLAY_VER()`, installs update/disable/check callbacks, enables async flip hooks for supported primary planes, chooses format tables and DRM plane functions, derives modifier capabilities, calls `drm_universal_plane_init()`, and creates DRM properties for rotation, color encoding/range, alpha, blend mode, zpos, damage clips, scaling filters, and color pipeline support.

Atomic validation enters `skl_plane_check()`. The path checks framebuffer/rotation/modifier legality in `skl_plane_check_fb()`, determines scaler limits, calls `intel_plane_check_clipping()`, converts damage to viewport-relative coordinates, computes GTT and per-color-plane surface offsets with `skl_check_plane_surface()`, validates destination/source coordinates and NV12 rotation constraints, applies protected-content state, hides fully transparent planes, and precomputes `plane_state->ctl`, `color_ctl`, and `cus_ctl` for the update hooks.

Surface handling is split by plane type. `skl_check_ccs_aux_surface()` computes CCS AUX plane offsets first. `skl_check_nv12_aux_surface()` handles UV/chroma plane dimensions and AUX alignment for semiplanar formats. `skl_check_main_surface()` calls `skl_calc_main_surface_offset()`, aligns the main surface relative to AUX constraints, enforces X-tile stride limits, verifies CCS coordinate matching, stores final `view.color_plane[]` offsets/x/y, and translates the source rectangle so later coordinate checks see hardware-relative coordinates.

Programming is separated into no-arm and arm phases. `skl_plane_update_noarm()` programs stride, position, size, and watermarks for pre-ICL style planes; `skl_plane_update_arm()` programs color key registers, offsets, AUX distance/offset, optional scaler, `PLANE_CTL`, and finally `PLANE_SURF` to arm the update. ICL+ uses `icl_plane_update_noarm()` and `icl_plane_update_arm()`, adding color pipeline programming, CC values, CUS control, input CSC for YUV HDR planes, black CSC load for protected content failure, selective fetch registers, pixel normalizer programming, and color pipeline arm commits.

Disable paths mirror update flow. `skl_plane_disable_arm()` writes watermarks then clears `PLANE_CTL` and `PLANE_SURF`. `icl_plane_disable_arm()` additionally clears HDR CUS, selective fetch control, pixel normalizer, and then disables the plane. `skl_disable_tiling()` is a recovery helper that clears compression or tiling depending on DPT use and re-arms `PLANE_SURF`.

Initial readout uses `skl_get_initial_plane_config()`. It reads `PLANE_CTL`, `PLANE_COLOR_CTL`, tiling/compression bits, rotation, `PLANE_SURF`, `PLANE_SIZE`, and `PLANE_STRIDE`, reconstructs FourCC/modifier/pitch/size, rejects unsupported joiner, DPT-disabled, and 90/270 readout cases, and returns an allocated `intel_framebuffer` through `intel_initial_plane_config`.

## Dependencies

The file depends heavily on DRM core helpers (`drm_atomic_helper`, blend, damage, FourCC, format modifiers) and local i915 display modules: color/color pipeline, display register access, display workarounds, framebuffer helpers, FBC, frontbuffer tracking, plane helpers, PSR/selective fetch state, scaler programming, watermark register programming, and hardware stepping/platform predicates.

Register programming relies on `skl_universal_plane_regs.h` for plane register definitions and `skl_watermark.h` for watermark/DDB data consumed by `skl_write_plane_wm()`.

## Integration Points

- The DRM plane object exposed by `drm_universal_plane_init()` is the external integration point for atomic commits.
- Watermark/DDB state from `crtc_state->wm.skl` is pushed through `skl_write_plane_wm()`, coupling this file to `skl_watermark.c`.
- FBC interacts through `intel_fbc_add_plane()`, FBC IDs, and pixel normalizer requirements for FP16.
- PSR2 selective fetch uses `crtc_state->enable_psr2_sel_fetch`, `psr2_sel_fetch_area`, and `SEL_FETCH_PLANE_*` registers.
- The color pipeline hooks (`intel_color_plane_program_pipeline()`, `intel_color_plane_commit_arm()`, and property init) connect plane programming to newer color management.
- Initial FB handoff integrates with early modeset readout through `intel_initial_plane_config`.

## Risks

- Generation-specific register semantics overlap; for example `PLANE_CTL_TILED_YF` is also tile4 on newer platforms, and alpha/color bits moved from `PLANE_CTL` to `PLANE_COLOR_CTL`.
- Surface/AUX offset calculations must keep AUX distance non-negative and CCS coordinates aligned with main coordinates. Mistakes can reject valid framebuffers or program invalid scanout offsets.
- Async flips cannot tolerate DDB/watermark changes, so callbacks and watermark logic must agree on when a full plane update is forced.
- Protected content paths can intentionally force black output; stale decrypt/force-black state would produce incorrect display content.
- Selective fetch coordinates depend on damage clipping and PSR2 state; off-by-one or chroma-subsampling mistakes risk partial updates.
- Boot framebuffer readout supports only a subset of hardware state and deliberately rejects unsupported rotation/joiner/DPT-disabled cases.

## Test/Build Signals

- Compile coverage should include this file with `CONFIG_DRM_I915` and recent display platforms enabled because many branches depend on platform macros.
- Useful runtime signals are KMS debug logs from plane validation failures, hardware state mismatch reports, underrun warnings, flip-done IRQ behavior, and initial framebuffer readout messages.
- Atomic modeset tests should cover linear/X/Y/Yf/tile4 modifiers, CCS/CC clear-color variants, NV12/P010/P012/P016, HDR planes, Y-plane linking, 90/270 rotation restrictions, horizontal reflection restrictions, async flip on primary planes, PSR2 selective fetch damage, and protected-content fallback.
- No build or test command was run for this documentation-only research item.
