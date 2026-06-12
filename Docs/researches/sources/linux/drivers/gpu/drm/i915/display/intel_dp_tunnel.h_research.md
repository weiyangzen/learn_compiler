# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_tunnel.h

## Purpose
This header exposes DP tunnel support to the i915 display stack while providing no-op stubs when DP tunnel support is not compiled in. It lets callers integrate tunnel detection and bandwidth accounting without scattering preprocessor checks.

## Important APIs and Data Structures
When tunnel support is enabled, the header declares detection, disconnect/destroy, suspend/resume, bandwidth-allocation query, inherited atomic cleanup, stream bandwidth compute/clear, atomic CRTC/link/state checks, commit-time bandwidth allocation, and tunnel manager init/cleanup APIs.

When support is disabled, inline stubs return neutral values: detection returns `-EOPNOTSUPP`, bandwidth allocation is false, atomic compute/check helpers return success, and cleanup/lifecycle functions are empty.

## Control Flow
Callers can unconditionally invoke the tunnel hooks during connector detection, atomic check, atomic commit, suspend/resume, and display initialization. The compile-time branch determines whether those calls execute real tunnel management or collapse to no-ops.

## Dependencies
The header includes `<linux/errno.h>` and `<linux/types.h>`. Real implementation declarations depend on forward-declared DRM connector/modeset and i915 atomic/connector/CRTC/display/link-limit structures. The compile condition distinguishes i915 and Xe tunnel support.

## Integration Points
This header is included by DP, MST, atomic, and bandwidth code that needs tunnel-aware behavior. It is the boundary between i915 display code and DRM DP tunnel manager functionality.

## Risks
The stubbed `intel_dp_tunnel_atomic_alloc_bw()` is declared as returning `int` even though the enabled implementation returns `void`; callers must be compatible with the actual compiled branch. Feature-disabled builds silently skip tunnel bandwidth management, so behavior must remain correct for non-tunneled links and unsupported tunnel hardware.

## Test and Build Signals
Build both enabled and disabled tunnel configurations to validate prototype compatibility and stub behavior. Runtime signals in enabled builds include tunnel manager creation, detection return values, BWA status, atomic bandwidth checks, and clean cleanup on display teardown.
