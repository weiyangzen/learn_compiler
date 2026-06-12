# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_link_training.h

## Purpose
This header defines the public link-training interface shared by DP, MST, compliance-test, and modeset code. It exposes capability probing, link parameter programming, train-set adjustment, start/stop training, UHBR SDP CRC setup, and debugfs registration.

## Important APIs and Data Structures
Declared APIs include DPRX/LTTPR capability readers, `intel_dp_link_training_set_mode()`, `intel_dp_link_training_set_bw()`, `intel_dp_get_adjust_train()`, `intel_dp_program_link_training_pattern()`, `intel_dp_set_signal_levels()`, `intel_dp_start_link_train()`, `intel_dp_stop_link_train()`, `intel_dp_dump_link_status()`, `intel_dp_128b132b_sdp_crc16()`, and `intel_dp_link_training_debugfs_add()`.

The inline helper `intel_dp_training_pattern_symbol()` masks off `DP_LINK_SCRAMBLING_DISABLE` to recover the TPS symbol value from a DPCD training-pattern byte. The header depends on `DP_RECEIVER_CAP_SIZE` and `DP_LINK_STATUS_SIZE` from DRM DP helpers.

## Control Flow
Callers use these functions during connector detection, MST probing, modeset enable, compliance testing, and diagnostics. The start/stop pair brackets active link training; lower-level helpers let callers program DPCD link mode or inspect/adjust training state without duplicating DP protocol logic.

## Dependencies
The header includes `<drm/display/drm_dp_helper.h>` and forward-declares i915 atomic, connector, CRTC state, and DP structures. Implementation dependencies remain hidden in the C file.

## Integration Points
This is the shared contract between `intel_dp.c`, `intel_dp_mst.c`, `intel_dp_test.c`, platform encoder code, and debugfs setup. MST uses the bandwidth/mode setters for probe preparation; compliance test code uses adjust and signal-level helpers for PHY patterns.

## Risks
The API assumes callers provide a valid `intel_dp` with initialized DPCD, source rate tables, platform callbacks, and connector attachment. Misordered calls, especially calling stop without start or programming bandwidth before DPCD capability setup, can leave the sink and hardware out of sync.

## Test and Build Signals
Build failures will catch signature drift across DP, MST, and test users. Runtime signals are successful normal modesets, MST topology probing, DP compliance tests, debugfs link forcing, and clean behavior on retraining/fallback paths.
