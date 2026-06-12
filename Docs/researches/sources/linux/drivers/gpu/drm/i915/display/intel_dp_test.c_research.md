# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_test.c

## Purpose
This file implements DisplayPort compliance-test handling for i915. It processes sink test requests, applies requested link/video/EDID/PHY test data, exposes debugfs status, and runs PHY test pattern programming on active DP links.

## Important APIs and Data Structures
Public APIs are `intel_dp_test_reset()`, `intel_dp_test_compute_config()`, `intel_dp_test_request()`, `intel_dp_test_phy()`, `intel_dp_test_short_pulse()`, and `intel_dp_test_debugfs_register()`. State is stored in `intel_dp->compliance`, including `test_type`, `test_active`, link rate/lane count, video pattern data, EDID result, and `struct drm_dp_phy_test_params`.

Important helpers include `intel_dp_autotest_link_training()`, `intel_dp_autotest_video_pattern()`, `intel_dp_autotest_edid()`, `intel_dp_autotest_phy_pattern()`, `intel_dp_process_phy_request()`, and `intel_dp_phy_pattern_update()`.

## Control Flow
On a test request, `intel_dp_test_request()` reads `DP_TEST_REQUEST`, dispatches to the matching autotest parser, stores requested state, and writes `DP_TEST_RESPONSE` with ACK/NAK bits. Link-training tests clamp computed link limits to the requested rate/lane count during config. Video-pattern tests accept only RGB color ramp with 6 or 8 bpc, set mode data, and mark the test active. EDID tests report checksum or failsafe status. PHY tests read requested pattern parameters and later program signal levels and test pattern registers.

`intel_dp_test_phy()` acquires modeset locks with deadlock backoff, finds an active DP pipe, skips non-master MST transcoders on display version 12+, computes train-set adjustments from DPCD link status, programs signal levels, writes lane training settings, and calls DRM helper code to set the sink's PHY test pattern.

Debugfs files expose test data, test type, and a writable test-active flag across connected non-MST DisplayPort connectors.

## Dependencies
The file depends on DRM DP test request constants, DRM PHY test helpers, i915 DDI registers, link-training helpers, MST master-transcoder helpers, connector/CRTC state, debugfs, and modeset lock infrastructure.

## Integration Points
Short HPD handling calls `intel_dp_test_request()` and `intel_dp_test_short_pulse()` to coordinate compliance-triggered reprobes or userspace hotplug events. Link configuration uses `intel_dp_test_compute_config()` to honor compliance constraints. Debugfs registration publishes the compliance state to test tools.

## Risks
Compliance handling intentionally restricts accepted video patterns and bit depths; broader sink requests will be NAKed. PHY tests operate on live active pipes and require careful modeset locking. Debugfs iterates all connected non-MST DP connectors and can present ambiguous output if multiple connectors are connected. The code has hardcoded custom/HBR2 patterns where comments indicate firmware limitations.

## Test and Build Signals
Build signals include DRM DP constant availability and DDI register macro compatibility. Runtime signals include correct ACK/NAK DPCD writes for each compliance request, forced link limits during modeset, debugfs visibility under `i915_dp_test_*`, successful PHY pattern programming, and absence of deadlocks in modeset lock acquisition.
