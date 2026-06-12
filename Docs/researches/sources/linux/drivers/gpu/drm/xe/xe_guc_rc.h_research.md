# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_rc.h

## Purpose
Declares GuC Render C-state lifecycle/control functions.

## Important APIs/Data Structures
- Forward declares `struct xe_guc`.
- Declares `xe_guc_rc_init()`, `xe_guc_rc_enable()`, and `xe_guc_rc_disable()`.
- Forward declares `enum slpc_gucrc_mode`, although this header does not expose a parameter using it.

## Control Flow
No executable flow exists. The API sequence is init during GuC setup, enable after hardware/GuC readiness, and disable during cleanup or platform fallback.

## Dependencies
No direct includes are required. The implementation supplies GuC CT, idle, and forcewake dependencies.

## Integration Points
Used by GuC initialization and power-management paths that need to hand RC6 control to or from GuC firmware.

## Risks
The interface hides forcewake and platform preconditions, so callers must follow driver init/teardown ordering. The unused forward enum may become stale if not needed by future API changes.

## Test/Build Signals
Build validates declaration/definition agreement. Runtime RC enable/disable behavior is validated through power-management tests and RC residency counters.
