# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp.c

## Purpose

`intel_dp.c` is the main i915 DisplayPort and embedded DisplayPort implementation. It handles DP/eDP connector setup, sink capability discovery, link rate and lane selection, mode validation, atomic CRTC configuration, DSC/FEC and pipe joiner decisions, secondary data packets, MST status, short/long HPD handling, eDP panel setup, PCON/LSPCON protocol conversion, link retraining, and suspend/resume cleanup.

## Important APIs and Data Structures

- Link helpers include `intel_dp_is_edp()`, `intel_dp_is_uhbr()`, `intel_dp_link_symbol_size()`, `intel_dp_link_symbol_clock()`, `intel_dp_max_link_rate()`, `intel_dp_max_lane_count()`, `intel_dp_compute_rate()`, `intel_dp_link_required()`, `intel_dp_effective_data_rate()`, and `intel_dp_max_link_data_rate()`.
- Sink/source capability state is stored in `struct intel_dp`: `dpcd`, `edp_dpcd`, `desc`, `downstream_ports`, `sink_rates`, `source_rates`, `common_rates`, `max_sink_lane_count`, `link`, `lane_count`, `link_rate`, `dfp`, `frl`, DSC-related cached DPCD, MST state, tunnel state, PSR/ALPM state, and AUX-backed CEC/DDC.
- `struct link_config_limits` carries min/max link rate, lane count, pipe bpp, and link bpp while computing uncompressed or DSC configurations.
- DSC-facing APIs include `intel_dp_has_dsc()`, `intel_dp_supports_fec()`, `intel_dp_supports_dsc()`, `intel_dp_dsc_get_slice_count()`, `intel_dp_dsc_compute_config()`, `intel_dp_dsc_valid_compressed_bpp()`, `intel_dp_compute_min_compressed_bpp_x16()`, `intel_dp_mode_valid_with_dsc()`, and sink decompression enable/disable helpers.
- Connector and lifecycle APIs include `intel_dp_init_connector()`, `intel_dp_detect()`, `intel_dp_get_modes()`, `intel_dp_hpd_pulse()`, `intel_dp_sync_state()`, `intel_dp_connector_sync_state()`, `intel_dp_encoder_flush_work()`, `intel_dp_encoder_suspend()`, `intel_dp_encoder_shutdown()`, `intel_dp_mst_suspend()`, and `intel_dp_mst_resume()`.
- SDP/infoframe APIs include `intel_dp_needs_vsc_sdp()`, `intel_dp_set_infoframes()`, `intel_read_dp_sdp()`, `intel_dp_sdp_min_guardband()`, and `intel_dp_compute_config_late()`.

## Control Flow

Connector initialization starts in `intel_dp_init_connector()`. It identifies DP versus eDP from VBT/platform data, initializes default sink limits, power sequencing, AUX, the DRM connector and helper tables, eDP panel metadata, source/sink/common rates, link params, MST stream encoders, connector properties, HDCP, PSR, and FRL state. eDP initialization is special: `intel_edp_init_connector()` initializes PPS, enables HPD detection, reads eDP DPCD and EDID/OpRegion data, applies VBT panel data, detects MSO and DSC, fixes up fixed modes, initializes panel/backlight state, and bails out if DPCD, fixed mode, or PPS setup is unusable.

Capability discovery flows through `intel_edp_init_dpcd()` for eDP and `intel_dp_get_dpcd()` for external DP. These read DPRX/LTTPR caps, DP/eDP DPCD, downstream info, sink count, branch descriptors, quirks, colorimetry, ALPM, PSR, DSC/FEC, supported link rates, and maximum lane counts. `intel_dp_update_sink_caps()` recomputes sink rates, lane caps, common rates, and sorted link configurations after DPCD changes. EDID detection then updates display info, VRR capability, downstream DFP limits, YCbCr 4:2:0 conversion support, PCON DSC caps, CEC, and DP subconnector properties.

Mode validation starts with CPU transcoder and simple DP restrictions, then adjusts eDP fixed-mode clocks, determines sink/output format, computes max link bandwidth, and iterates candidate joiner counts with `for_each_joiner_candidate()`. For each candidate it checks panel fitter constraints, DSC availability and slice count, bandwidth sufficiency, joiner DSC requirements, max plane size, dot-clock limits, and downstream TMDS/FRL constraints.

Atomic config starts in `intel_dp_compute_config()`. It applies fixed panel config, rejects unsupported timings, tries output-format/link computation while respecting downstream limits first, falls back to less strict downstream limits, applies panel fitting or YCbCr420 handling, sets limited RGB range, enhanced framing or UHBR master transcoder fields, handles eDP MSO splitter timing, computes audio, M/N values, min hblank, VRR, Adaptive Sync SDP, PSR, ALPM, DRRS, VSC SDP, HDR metadata SDP, and DP tunnel stream bandwidth.

Link selection is handled by `intel_dp_compute_link_config()`, which iterates joiner candidates and delegates to `intel_dp_compute_link_for_joined_pipes()`. That path first tries uncompressed link limits and `intel_dp_compute_link_config_wide()` to maximize bpp while preferring lower clocks and wider lane counts. It falls back to DSC when uncompressed bandwidth/dot-clock checks fail, when DSC is forced, or when joiners require compression. DSC config computes input pipe bpp, compressed bpp, FEC requirements, slice geometry, VDSC parameters, and bandwidth feasibility.

HPD handling distinguishes long and short pulses. A long HPD enables DPCD probing, performs a DPRX cap read for DP tunnel progress, resets link params, invalidates source OUI, and requests full detection by returning `IRQ_NONE`. Short pulse handling reads and acknowledges ESI IRQ vectors, compares sink count, handles DP automated test, HDCP, sink-specific IRQs, link status changes, HDMI link status changes, DP tunnel IRQs, CEC, downstream-port changes, PSR, ALPM errors, and compliance-test status. MST short-pulse handling loops over ESI vectors, calls the DRM MST core, acks events, and defers link-service reprobes as needed.

Link health and recovery use `intel_dp_needs_link_retrain()`, `intel_dp_check_link_state()`, `intel_dp_link_check()`, and `intel_dp_retrain_link()`. They avoid retraining inactive links or links controlled by PSR, validate cached link params, read link status, check 8b/10b or 128b/132b channel equalization, gather active pipes under modeset locks, and commit affected pipes to retrain.

## Dependencies

The file depends heavily on DRM DP helper APIs for DPCD, DSC, MST, tunnels, CEC, EDID, bandwidth math, link status, and PCON operations. It integrates with i915 display modules for DDI, MST, AUX, HDCP, link training, tunnel bandwidth, backlight, PPS, PSR, ALPM, VRR, DRRS, audio, color, panel fitting, VBT, quirks, Type-C, LSPCON, hotplug IRQs, modeset locking, and display power/runtime PM. It also uses generic Linux helpers for sorting, timekeeping, polling, memory allocation, sequence buffers, notifier/logging, and fixed-point math.

## Integration Points

- `intel_dp.h` exposes the public entry points used by DDI, MST, atomic modeset, hotplug, audio, PSR/ALPM, HDCP, and panel/backlight code.
- `intel_dp_aux.c` supplies the `drm_dp_aux` transport used for DPCD, EDID-over-AUX, CEC-over-AUX, PCON, DSC, and power-state transactions.
- DRM connector callbacks route force, detect, get-modes, mode-valid, atomic-check, register/unregister, duplicate/destroy state, and OOB hotplug handling into this file.
- MST integration is through `intel_dp_mst_encoder_init()`, topology-manager state, MST root connector atomic checks, MST HPD IRQ handling, and suspend/resume topology-manager calls.
- Atomic enable/disable paths call DSC decompression toggles, protocol-converter configuration, infoframe programming, link state sync, and late SDP guardband validation.
- eDP panel code uses this file for fixed-mode setup, VBT bpp fixes, MSO mode expansion, backlight/PPS sequencing, PSR/ALPM/DRRS capability initialization, and panel orientation/scaling properties.

## Risks

DP link configuration has several coupled constraints: source/sink rates, LTTPR caps, Type-C lane availability, DP tunnels, joiners, DSC/FEC overhead, bpp, output format, and downstream PCON/TMDS/FRL limits. A local change can regress unrelated sinks if it changes the order of fallbacks or the min/max limit calculation.

DSC state is especially sensitive. The file mixes sink capabilities, branch capabilities, source limits, fractional-bpp rules, eDP special cases, MST special cases, joiner RAM limits, and throughput quirks. Incorrect compressed bpp or slice decisions can cause mode rejection, underruns, or broken decompression on a branch/sink.

HPD and link retraining paths are race-prone because they run around connector commits, MST topology changes, PSR ownership of the main link, DP tunnel IRQs, and Type-C live-status locks. Returning the wrong IRQ status can suppress required reprobes or trigger unnecessary full detection.

Power and AUX sequencing is fragile for eDP. DPCD/EDID reads require VDD/PPS state, long/short eDP HPD pulses can be generated by VDD transitions, and source OUI writes have timing requirements for HDR backlight controls.

Many platform conditionals are hardware workarounds rather than generic policy. Examples include HBR2 eDP quirks, display-version-specific source rates, non-DDI hdisplay restrictions, display 14/20 ESI read splitting, platform-specific eDP/Type-C support, and PCON/LSPCON fallback behavior.

## Test and Build Signals

Compile coverage should include DP-only, eDP, MST, DSC/FEC, HDCP, PSR, ALPM, VRR, LSPCON/PCON, Type-C, and DP tunnel configurations. Important runtime signals are DRM KMS debug logs for source/sink/common rates, link limits, DSC computed bpp/slice count, MST mode selection, FRL training, DFP limits, EDID/VRR capability, HPD IRQ vectors, link-status dumps, and modeset retry/retrain messages.

Useful validation covers external SST hotplug/unplug, MST hub topology changes, sink-count changes, link retraining after short HPD, suspend/resume, eDP boot without external HPD loops, eDP panel fixed modes and backlight, DSC modes on SST/MST/eDP, UHBR 128b/132b modes, YCbCr420 fallback, HDR metadata SDP, Adaptive Sync SDP, PCON HDMI 2.1 FRL fallback to TMDS, and DP tunnel bandwidth changes.
