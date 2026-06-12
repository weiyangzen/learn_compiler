# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_test.h

## Purpose
This header publishes DisplayPort compliance-test hooks used by DP detection, modeset computation, PHY handling, and debugfs registration.

## Important APIs and Data Structures
It declares `intel_dp_test_reset()`, `intel_dp_test_request()`, `intel_dp_test_compute_config()`, `intel_dp_test_phy()`, `intel_dp_test_short_pulse()`, and `intel_dp_test_debugfs_register()`. It forward-declares `struct intel_crtc_state`, `struct intel_display`, `struct intel_dp`, and `struct link_config_limits`.

## Control Flow
DP hotplug/test handling calls `intel_dp_test_request()` to parse sink DPCD requests and `intel_dp_test_short_pulse()` to decide whether userspace hotplug or reprobe work is needed. Modeset computation calls `intel_dp_test_compute_config()` to override bpp/link limits. PHY-test workers call `intel_dp_test_phy()` when a PHY pattern test is active.

## Dependencies
The header includes `<linux/types.h>` for `bool`. Implementation dependencies on DRM DP constants, debugfs, DDI registers, and modeset locks are hidden in the C file.

## Integration Points
This is the interface between compliance-test logic and the main DP connector/link pipeline. Debugfs setup calls `intel_dp_test_debugfs_register()` during display debugfs initialization.

## Risks
Callers must reset compliance state between automated requests with `intel_dp_test_reset()` or stale test data can affect later link configuration. The compute hook should only be applied to the DP instance whose compliance state was populated.

## Test and Build Signals
Build failures catch prototype drift. Runtime validation comes from DP CTS flows: link-training request handling, video pattern constraints, EDID checksum reporting, PHY pattern programming, and debugfs test state reporting.
