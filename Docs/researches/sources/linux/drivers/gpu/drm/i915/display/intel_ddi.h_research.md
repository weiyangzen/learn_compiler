# Research: sources/linux/drivers/gpu/drm/i915/display/intel_ddi.h

## Purpose

`intel_ddi.h` is the public interface for the i915 DDI implementation. It exposes DDI register helpers, modeset sequencing hooks, clock helpers, hardware readout helpers, DP FEC/MSA/payload helpers, HDCP bit toggling, PLL sanitation, voltage-level computation, and encoder initialization to the rest of the display driver.

## Important APIs and Data Structures

- Forward declarations keep the header lightweight: `struct intel_encoder`, `struct intel_display`, `struct intel_crtc_state`, `struct intel_atomic_state`, `struct intel_connector`, `struct intel_dp`, `struct intel_dpll`, and related DRM/i915 types.
- `dp_tp_ctl_reg()` maps an encoder and CRTC state to the proper DP transport control register.
- Clock API: `intel_ddi_enable_clock()`, `intel_ddi_disable_clock()`, `intel_ddi_get_clock()`, Haswell-specific `hsw_ddi_enable_clock()`, `hsw_ddi_disable_clock()`, `hsw_ddi_is_clock_enabled()`, `icl_ddi_combo_get_pll()`, and `intel_ddi_port_pll_type()`.
- Modeset and transcoder API: `intel_ddi_config_transcoder_func()`, `intel_ddi_enable_transcoder_func()`, `intel_ddi_disable_transcoder_func()`, `intel_ddi_enable_transcoder_clock()`, and `intel_ddi_disable_transcoder_clock()`.
- DP support API: `intel_ddi_clear_act_sent()`, `intel_ddi_wait_for_act_sent()`, `intel_ddi_wait_for_fec_status()`, `intel_ddi_set_dp_msa()`, and `intel_ddi_set_vc_payload_alloc()`.
- Encoder lifecycle/readout API: `intel_ddi_init()`, `intel_ddi_get_hw_state()`, `hsw_ddi_get_config()`, `intel_ddi_connector_get_hw_state()`, and `intel_ddi_update_active_dpll()`.
- Signal and security helpers: `hsw_prepare_dp_ddi_buffers()`, `intel_wait_ddi_buf_idle()`, `intel_ddi_compute_min_voltage_level()`, `intel_ddi_toggle_hdcp_bits()`, `intel_ddi_sanitize_encoder_pll_mapping()`, and `intel_ddi_level()`.

## Control Flow

This header does not implement control flow itself. It defines the callable boundaries used by display initialization, atomic modeset phases, DP/HDMI helper modules, HDCP code, and platform-specific display code. The central flow is: initialize an encoder through `intel_ddi_init()`, compute or read back state through the exposed config/readout functions, program clocks and transcoders through the clock/transcoder helpers, run DP-specific payload/FEC/MSA helpers during link setup, and use update/sanitize helpers during fastsets and resume/takeover.

## Dependencies

The only direct include is `i915_reg_defs.h`, needed for `i915_reg_t`. All other types are forward-declared, which avoids forcing the full DDI implementation dependency graph on users of the header.

## Integration Points

- `intel_ddi.c` provides the implementations for these declarations.
- DP link training, MST, and payload management use the DP transport register, ACT, FEC, and MSA helpers.
- DPLL and clock manager code use the DDI clock helper declarations and `enum icl_port_dpll_id` return path.
- HDCP code calls `intel_ddi_toggle_hdcp_bits()` against a selected transcoder.
- Display probe code calls `intel_ddi_init()` for VBT-described DDI ports.

## Risks

- The header exposes many sequencing-sensitive routines; callers must respect the modeset order expected by `intel_ddi.c`.
- `intel_ddi_disable_transcoder_clock()` has an extra space in `const  struct intel_crtc_state *`, which is harmless stylistically but worth preserving only if no cleanup is intended.
- The header uses forward declarations, so API changes can compile here while still breaking implementation-side assumptions about struct fields.
- Several functions are platform-sensitive despite generic names, so misuse outside the expected DDI contexts can program the wrong register set.

## Test and Build Signals

- Build failures in this header surface quickly because it is included by multiple display modules.
- A useful compile check is any i915 display build that includes DDI, DP, HDMI, HDCP, and DPLL code.
- Runtime validation comes from exercising callers of the exported APIs: encoder probe, DP/HDMI modeset, FEC enable/disable, HDCP toggle, hardware state readout, and PLL sanitation.
