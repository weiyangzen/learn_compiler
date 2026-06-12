# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_link_training.c

## Purpose
This file implements DisplayPort link training for i915, covering LTTPR discovery, 8b/10b clock recovery and channel equalization, 128b/132b UHBR training, fallback retraining, SDP CRC16 setup, and debugfs controls for forcing or observing link parameters.

## Important APIs and Data Structures
Public entry points include `intel_dp_read_dprx_caps()`, `intel_dp_init_lttpr_and_dprx_caps()`, `intel_dp_lttpr_transparent_mode_enabled()`, `intel_dp_link_training_set_mode()`, `intel_dp_link_training_set_bw()`, `intel_dp_get_adjust_train()`, `intel_dp_program_link_training_pattern()`, `intel_dp_set_signal_levels()`, `intel_dp_start_link_train()`, `intel_dp_stop_link_train()`, `intel_dp_dump_link_status()`, `intel_dp_128b132b_sdp_crc16()`, and `intel_dp_link_training_debugfs_add()`.

Important state lives in `struct intel_dp`: `dpcd`, `lttpr_common_caps`, `lttpr_phy_caps`, `train_set`, `link.active`, forced rate/lane/debug fields, fallback max rate/lane, HOBL failure flags, and platform callback pointers such as `set_link_train`, `set_idle_link_train`, `voltage_max`, and `preemph_max`.

## Control Flow
Capability setup reads DPRX DPCD and, on suitable non-eDP platforms, probes LTTPR common capabilities. If LTTPRs are present, it attempts non-transparent mode, reads each LTTPR PHY's caps, and later trains LTTPRs from farthest downstream toward the source before training the DPRX.

For 8b/10b links, `intel_dp_start_link_train()` blocks HPD, initializes LTTPR/DPRX caps, writes downspread/channel-coding/link-rate settings, then runs clock recovery with TPS1 followed by channel equalization using TPS2, TPS3, or TPS4. Training set updates are derived from sink adjust requests and clamped to source/LTTPR voltage and pre-emphasis limits.

For UHBR 128b/132b links, training uses TPS1/TPS2 with TX FFE presets, waits for lane EQ, interlane alignment, and CDS completion under spec-defined deadlines, then leaves the expected TPS2 state on failure to avoid stuck transcoder behavior. Stop training marks the link active, disables DPCD training patterns, handles UHBR intra-hop clearing, unblocks HPD, and queues link checks.

On repeated failures, fallback logic first retries eDP with max parameters, then reduces rate/lane parameters subject to forced debug settings and eDP bandwidth requirements. It queues a modeset retry or disables retraining if no fallback is possible.

## Dependencies
The file depends on DRM DP helper functions for DPCD caps, LTTPR operations, link-status parsing, training pattern registers, delays, and UHBR status bits. It integrates with i915 encoder callbacks, hotplug/link-check work, panel fixed modes, atomic state, debugfs, and platform display-version quirks.

## Integration Points
Modeset enable calls `intel_dp_start_link_train()` before the port becomes active and `intel_dp_stop_link_train()` afterward. MST probing reuses `intel_dp_link_training_set_mode()` and `intel_dp_link_training_set_bw()` to program link parameters. Debugfs files allow forcing rate, lane count, forced training failure, and retrain behavior for validation. Compliance and PHY test code reuses training-set calculation and signal-level programming.

## Risks
Link training is highly timing-sensitive and platform-specific. LTTPR detection must be avoided where AUX timeout is too short, and changing LTTPR transparent/non-transparent mode on an active link can break synchronization. Fallback must not choose a rate/lane combination that cannot carry an eDP fixed mode. UHBR failure paths must still leave the hardware in a state the transcoder expects. Debugfs forced settings can prevent fallback and should remain bounded.

## Test and Build Signals
Build signals include DRM DP helper API compatibility and debugfs attribute definitions. Runtime signals include successful training at multiple rates/lane counts, LTTPR dock operation, UHBR 128b/132b links, fallback retraining behavior after forced failures, absence of long-HPD loops, and KMS logs for clock recovery, channel EQ, CDS, and max-swing failures.
