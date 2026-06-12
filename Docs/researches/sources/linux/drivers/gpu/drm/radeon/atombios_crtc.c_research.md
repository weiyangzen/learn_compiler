# Research: sources/linux/drivers/gpu/drm/radeon/atombios_crtc.c

## Purpose

This file implements the AtomBIOS-backed DRM CRTC programming path for Radeon display hardware. It bridges DRM modesetting callbacks to AtomBIOS command tables, while also directly programming AVIVO/Evergreen-era scanout registers for framebuffer base, pixel format, tiling, viewport, vblank, scaler, overscan, PLL, and power state handling.

## Important APIs/Data Structures

- `radeon_atombios_init_crtc()` initializes per-CRTC offsets, resets PLL/encoder/connector state, and attaches `atombios_helper_funcs` to the DRM CRTC.
- `atombios_helper_funcs` provides the DRM helper callback surface: `dpms`, `mode_fixup`, `mode_set`, `mode_set_base`, `prepare`, `commit`, `disable`, and `get_scanout_position`.
- `atombios_crtc_mode_set()` is the main mode programming entry point. It programs PLLs, timings, scanout base, overscan, scaler state, cursor state, and `radeon_crtc->hw_mode`.
- `atombios_crtc_set_base()` dispatches framebuffer base programming to `dce4_crtc_do_set_base()`, `avivo_crtc_do_set_base()`, or legacy `radeon_crtc_do_set_base()`.
- `struct radeon_crtc` carries the local modeset state used throughout this file: `crtc_id`, `crtc_offset`, `pll_id`, `adjusted_clock`, `pll_flags`, `bpc`, spread-spectrum state, attached encoder, connector, borders, scaling mode, and enable state.
- AtomBIOS parameter unions such as `union atom_enable_ss`, `union adjust_pixel_clock`, and `union set_pixel_clock` let one call site handle multiple AtomBIOS table revisions.

## Control Flow

- Mode validation/fixup starts in `atombios_crtc_mode_fixup()`. It finds the encoder currently routed to the CRTC, records the connector, applies Radeon scaling fixups, prepares adjusted PLL data through `atombios_crtc_prepare_pll()`, then selects a usable PPLL with `radeon_atom_pick_pll()`.
- PLL preparation computes color depth, spread-spectrum policy, and an adjusted pixel clock. `atombios_adjust_pll()` handles HDMI deep color, DP link clocks, dual-link DVI, DVO quirks, firmware `AdjustDisplayPll` revisions, and PLL flag selection.
- `atombios_crtc_mode_set()` programs the selected PLL with `atombios_crtc_set_pll()`, then emits CRTC timing tables. DCE4 uses DTD timing, AVIVO selects DTD versus legacy timing for TV/CV, and pre-AVIVO also applies `radeon_legacy_atom_fixup()`.
- Scanout base programming pins the current framebuffer BO in VRAM, derives hardware format and endian swap fields from DRM fourcc format, applies tiling fields, disables VGA overlay for the pipe, writes primary/secondary surface addresses, pitch, viewport, and update mode, then unpins the old framebuffer if provided.
- DPMS sequencing uses `atombios_crtc_dpms()`: on enables the CRTC, memory requests, unblanks, vblank, LUT, and power management clocks; off disables vblank, blanks, disables memory requests and CRTC, then recomputes power clocks.
- Disable flow turns off DPMS, unpins the current framebuffer, disables the GRPH block, optionally powergates DCE6 CRTCs, and disables the PPLL only when no other enabled CRTC shares it.

## Dependencies

- DRM core and helper types from `drm_fixed.h`, `drm_fourcc.h`, `drm_framebuffer.h`, `drm_modeset_helper_vtables.h`, and `drm_vblank.h`.
- Radeon core state and helpers from `radeon.h`, including `struct radeon_device`, `struct radeon_crtc`, BO pin/unpin helpers, PLL computation, cursor reset, bandwidth update, LUT load, and power-management clock recomputation.
- AtomBIOS execution and table metadata from `atom.h` and `atom-bits.h`, especially `GetIndexIntoMasterTable()`, `atom_parse_cmd_header()`, `atom_execute_table()`, and `atom_execute_table_scratch_unlocked()` style table contracts.
- Hardware register constants and macros for AVIVO, Evergreen, SI, CIK, PLLs, VGA controls, graph controls, LUT bypass, and tiling fields.

## Integration Points

- The file is part of the DRM modeset pipeline: encoder helpers prepare and route an encoder, then these CRTC helpers program timings and scanout for that CRTC.
- Encoder-side state is consumed through `radeon_crtc->encoder`, `atombios_get_encoder_mode()`, `radeon_get_connector_for_encoder()`, and DP bridge queries.
- DisplayPort link configuration set by `atombios_dp.c` is consumed through connector private data when selecting DP clocks and PLL behavior.
- Framebuffer memory management integrates with GEM/TTM through `gem_to_radeon_bo()`, `radeon_bo_reserve()`, `radeon_bo_pin()`, `radeon_bo_get_tiling_flags()`, and `radeon_bo_unpin()`.
- AtomBIOS firmware tables are the hardware abstraction boundary for CRTC enable/blank/timing/scaler/PLL/spread-spectrum commands.

## Risks

- PLL sharing is subtle. Incorrect `pll_id` selection or disable logic can blank another active CRTC that shares the same PPLL.
- AtomBIOS table revision handling is broad and hardware-specific. Unsupported or misinterpreted revisions produce `DRM_ERROR()` paths or incorrect clock programming.
- Framebuffer format and tiling programming must match hardware generation. A wrong bank, tile split, endian, crossbar, or LUT-bypass field can corrupt scanout.
- Several paths use direct register writes around AtomBIOS calls. Ordering mistakes around VGA disable, update locks, surface addresses, or GRPH enable can cause flicker or stale scanout.
- Spread-spectrum enable/disable is guarded against shared PLL use; changes here can disturb active displays or cause unstable links.

## Test/Build Signals

- Build signal: successful compilation confirms the file still matches the many AtomBIOS parameter structs, DRM helper signatures, and Radeon register macros it depends on.
- Modeset signal: CRTC helper callbacks should support mode validation, mode set, framebuffer panning, DPMS transitions, and CRTC disable without returning `-EINVAL` except for unsupported formats or unavailable PLLs.
- Runtime debug signal: errors such as `Unknown table version`, `Unsupported screen format`, and `unable to allocate a PPLL` identify table, framebuffer, or resource-selection failures.
- Visual signal: correct operation is visible as stable scanout, correct colors and channel order, no unexpected LUT precision loss for 10-bit formats, and no flicker during page flips or DPMS.
- Power/display signal: `radeon_pm_compute_clocks()` and `radeon_bandwidth_update()` are called after state changes, so regressions may appear as bandwidth underflow, clock selection errors, or display instability rather than immediate build failures.
