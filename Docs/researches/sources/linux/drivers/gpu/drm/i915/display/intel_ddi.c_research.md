# Research: sources/linux/drivers/gpu/drm/i915/display/intel_ddi.c

## Purpose

`intel_ddi.c` is the main Intel i915 Display Data Interface implementation for digital display ports. It owns DDI encoder setup, clock and PLL mapping, PHY signal programming, DisplayPort and HDMI enable/disable sequencing, hardware readout, hotplug handling, link retraining hooks, connector initialization, and platform-specific encoder callback selection. The file spans Haswell-style DDI programming through newer Type-C, DP 2.x, C10/C20, SNPS, and LT PHY paths.

## Important APIs and Data Structures

- Public entry points include `intel_ddi_init()`, `intel_ddi_get_hw_state()`, `intel_ddi_enable_clock()`, `intel_ddi_disable_clock()`, `intel_ddi_get_clock()`, `hsw_prepare_dp_ddi_buffers()`, `intel_wait_ddi_buf_idle()`, `intel_ddi_config_transcoder_func()`, `intel_ddi_enable_transcoder_func()`, `intel_ddi_disable_transcoder_func()`, `intel_ddi_wait_for_fec_status()`, `intel_ddi_set_dp_msa()`, `intel_ddi_connector_get_hw_state()`, `intel_ddi_compute_min_voltage_level()`, `intel_ddi_toggle_hdcp_bits()`, `intel_ddi_sanitize_encoder_pll_mapping()`, `intel_ddi_level()`, and `intel_ddi_update_active_dpll()`.
- Encoder behavior is installed through `struct intel_encoder` callbacks: `compute_output_type`, `compute_config`, `compute_config_late`, `pre_pll_enable`, `pre_enable`, `enable`, `disable`, `post_disable`, `post_pll_disable`, `update_pipe`, `get_hw_state`, `get_config`, `set_signal_levels`, clock callbacks, and suspend/shutdown hooks.
- `struct intel_digital_port` carries per-port DP/HDMI state such as `dp`, `hdmi`, `aux_ch`, `ddi_io_wakeref`, lane reversal, DDI A lane sharing state, TC lock operations, and max lane count.
- `struct intel_crtc_state` is the central mode contract. The file reads and writes fields such as `cpu_transcoder`, `lane_count`, `port_clock`, `pipe_bpp`, `output_types`, `mst_master_transcoder`, `master_transcoder`, `sync_mode_slaves_mask`, `fec_enable`, `splitter`, `dp_m_n`, `infoframes`, and DPLL state.
- `index_to_dp_signal_levels[]` maps buffer translation table indices to DisplayPort voltage swing and pre-emphasis values. `intel_ddi_level()` converts current HDMI or DP training state into a buffer translation entry index.

## Control Flow

Initialization starts in `intel_ddi_init()`. It reads the VBT encoder port, rejects absent straps, duplicate ports, HTI-reserved PHYs, unsupported DSI, and unsupported output combinations, allocates an `intel_digital_port`, initializes the DRM encoder, installs generic DDI callbacks, then selects platform-specific clock, readout, signal-level, buffer-translation, HPD, AUX, Type-C, and connector callbacks. DP connectors are initialized before LSPCON/HDMI where required.

Modeset computation flows through `intel_ddi_compute_output_type()`, `intel_ddi_compute_config()`, and `intel_ddi_compute_config_late()`. HDMI delegates to HDMI compute helpers, DP delegates to DP compute helpers, and late compute can mark port-sync master/slave transcoder relationships for tiled DP outputs.

PLL and clock handling is split by platform. Haswell uses `PORT_CLK_SEL`, Skylake uses `DPLL_CTRL2`, ICL/TGL-style combo and TC ports use `ICL_DPCLKA_CFGCR0` plus `DDI_CLK_SEL`, DG1 and RKL/ADL-S have custom clock select layouts, DG2 uses MPLLB helpers, and MTL/LT paths delegate to `intel_mtl_pll_*`. `intel_ddi_enable_clock()` and `intel_ddi_disable_clock()` dispatch through callbacks selected at init time.

DP pre-enable is split into platform-specific routines: `hsw_ddi_pre_enable_dp()`, `tgl_ddi_pre_enable_dp()`, and `mtl_ddi_pre_enable_dp()`. They program link parameters, configure DDI buffer state, enable panel power, map PLLs, acquire IO/AUX power, program Type-C/MG/DP mode where needed, configure transcoders, set signal levels, power lanes, configure FEC and protocol converters, run link training, transition to normal training state, and write DSC PPS where applicable.

HDMI pre-enable is handled by `intel_ddi_pre_enable_hdmi()`, while HDMI final enable is in `intel_ddi_enable_hdmi()`. It configures sink scrambling, prepares HDMI DDI buffers where applicable, enables newer D2D links, applies signal levels and platform workarounds, powers lanes, builds `DDI_BUF_CTL`, and enables the port buffer.

Final enable in `intel_ddi_enable()` programs DP 2.x virtual frequency/payload bits when needed, enables the transcoder function and VRR, enables the transcoder, waits for FEC live state, turns vblank reporting on, then dispatches to HDMI or DP final enable and enables HDCP.

Disable and post-disable are similarly staged. `intel_ddi_disable()` handles HDCP and output-specific sink/panel cleanup. `intel_ddi_post_disable_hdmi_or_sst()` disables the transcoder and DP2 payload state for SST. `intel_ddi_post_disable_dp()` and `intel_ddi_post_disable_hdmi()` disable buffers, FEC, transcoder clock, panel power, IO power, DDI clock, D2D/TBT selection, infoframes, and dual-mode TMDS output.

Hardware readout flows from platform-specific `*_get_config()` functions into `intel_ddi_get_clock()`/DPLL readout and then `intel_ddi_get_config()`. The DDI function control register is decoded into HDMI, DVI, FDI, DP SST, DP MST, or DP 128b/132b state; M/N values, FEC, splitter/MSO, audio, infoframes, PSR, SDP, and port sync state are also read.

## Dependencies

The implementation depends heavily on display core types, MMIO register definitions, DPLL helpers, DP/HDMI helpers, Type-C helpers, PHY modules, power-domain helpers, HDCP, audio, PSR, DSC, ALPM, VRR, link training, hotplug, and panel/backlight helpers. Within this work item, it directly relies on `intel_ddi.h` for declarations, `intel_ddi_buf_trans.h` for buffer translation callback data, and `intel_de.h` for display-engine MMIO access and wait helpers.

## Integration Points

- DRM encoder lifecycle: `intel_ddi_funcs` plugs reset, destroy, and late-register behavior into DRM encoder operations.
- Atomic modeset: encoder callbacks installed in `intel_ddi_init()` are called by the i915 modeset pipeline during compute, pre-PLL, pre-enable, enable, disable, post-disable, and update-pipe phases.
- DP link training: `intel_ddi_init_dp_connector()` installs `prepare_link_retrain`, `set_link_train`, and `set_idle_link_train` hooks consumed by DP training code.
- Buffer translation: `intel_ddi_buf_trans_init()` selects the `encoder->get_buf_trans` implementation used by `intel_ddi_level()` and signal-level programming paths.
- Power management: DDI lane, IO, AUX, Type-C, and transcoder power domains are acquired and released across modeset and readout paths.
- Hotplug: `intel_ddi_hotplug()` combines generic encoder hotplug handling with Type-C link reset, HDMI SCDC link reset, DP link checks, and retry policy.

## Risks

- The file encodes many platform conditionals; incorrect display version, port, PHY, or Type-C classification can select the wrong clock or signal path.
- DP MST and DP 2.x 128b/132b use overlapping register modes, so readout and disable paths must distinguish SST, MST, UHBR, and active MST stream state carefully.
- Power-domain references must balance across pre-enable, post-disable, post-PLL-disable, Type-C link acquisition, AUX power, and error paths.
- FEC enable has hardware-dependent timing and retry behavior; failures can require modeset retry or leave link state inconsistent.
- DDI buffer idle/active waits use platform-specific assumptions and timeout workarounds.
- HDMI SCDC/scrambling recovery intentionally triggers full modesets, so lock ordering and commit state checks matter.

## Test and Build Signals

- This source is compiled only as part of the i915 display driver; useful build coverage is a kernel build including `drivers/gpu/drm/i915/display`.
- Runtime signals include DRM warnings/errors for missing PLLs, unsupported signal levels, DDI buffer idle/active timeouts, FEC timeout, invalid splitter config, invalid I_boost, and inconsistent MST/non-MST pipe readout.
- Focused validation should include DP SST, DP MST, eDP, HDMI, Type-C DP-alt/TBT, UHBR/DP2, FEC, DSC, PSR/panel replay, port sync, and hotplug/retrain scenarios on representative platforms.
