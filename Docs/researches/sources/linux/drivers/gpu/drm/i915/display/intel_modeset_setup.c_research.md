# Research: sources/linux/drivers/gpu/drm/i915/display/intel_modeset_setup.c

## Purpose
This file reconstructs the display hardware modeset state at driver load or resume and sanitizes inherited BIOS/runtime state into a coherent DRM atomic state. It reads CRTCs, encoders, connectors, planes, DPLLs, watermarks, bandwidth, CDCLK, and power-domain ownership, then disables unsafe or inconsistent hardware before normal atomic modesets proceed.

## Important APIs/Data Structures
The public entry point is `intel_modeset_setup_hw_state()`. Key data structures are `struct intel_display`, `struct intel_crtc`, `struct intel_crtc_state`, `struct intel_encoder`, `struct intel_connector`, `struct intel_plane_state`, and `struct intel_pmdemand_state`. Internal helpers include `intel_modeset_readout_hw_state()`, `intel_sanitize_encoder()`, `intel_sanitize_crtc()`, `intel_crtc_disable_noatomic()`, `intel_crtc_copy_hw_to_uapi_state()`, and `readout_plane_state()`.

## Control Flow
Setup takes `POWER_DOMAIN_INIT`, applies early display workarounds, disables VGA, then reads hardware state for all CRTCs, planes, encoders, connectors, and DPLLs. It computes inherited CRTC state, populates UAPI connector/encoder masks, initializes clock and bandwidth state, and gathers encoder power domains. Sanitization then touches PCH state, CMTG, vblank, DMC pipe state, FBC, legacy plane mapping, encoder consistency, connector atomic state, CRTC link state, DPLL state, and watermark state. If a CRTC must be forced off, the code disables planes first, orders joiner and port-sync pipes carefully, calls the platform CRTC disable hook with an internal atomic state, then resets associated CRTC/encoder/connector state.

## Dependencies
The implementation depends on DRM atomic helpers, Intel display core state, power domains, DPLL, DMC, watermarks, FBC, PCH display, TC link reset, CDCLK, DBuf/BW accounting, vblank, VGA disable, and PM demand helpers.

## Integration Points
It is an early modeset bootstrap path used before ordinary commits. It supplies sanitized atomic state to later modeset verification, connector registration, power-domain tracking, watermark programming, and DPLL ownership logic.

## Risks
The riskiest paths are noatomic disable ordering for port-sync/joiner topologies, stale connector references, BIOS-misprogrammed DPLL state, TC link-reset timing, and inherited color/LUT state copied into UAPI objects. Any missed power-domain or PLL reference can cause later suspend/resume or modeset failures.

## Test/Build Signals
Build coverage needs the full i915 display configuration because this file calls many platform hooks. Runtime signals are `drm_dbg_kms()` readout/sanitize messages, WARNs from pipe mask invariants, and state dumps tagged `setup_hw_state`.
