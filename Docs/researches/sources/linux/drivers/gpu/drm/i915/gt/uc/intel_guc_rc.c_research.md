# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_rc.c

## Purpose
`intel_guc_rc.c` controls GuC-managed RC power state handling. It detects platform support, records selection state, and sends GuC actions to switch RC control between firmware and host.

## Important APIs/Data Structures
Public functions are `intel_guc_rc_init_early()`, `intel_guc_rc_enable()`, and `intel_guc_rc_disable()`. Internal helpers are `__guc_rc_supported()`, `__guc_rc_selected()`, `guc_action_control_gucrc()`, and `__guc_rc_control()`.

## Control Flow
Early init marks RC supported only when GuC submission is supported and the graphics version is Gen12 or newer. It selects RC when GuC submission is selected. Enable/disable verify the UC actually uses GuC RC and that GuC is ready, send `INTEL_GUC_ACTION_SETUP_PC_GUCRC` with firmware-control or host-control mode, normalize positive protocol returns to `-EPROTO`, and log the result.

## Dependencies
The file depends on GuC submission selection state, platform graphics version checks, GuC send helpers, GT/UC use helpers, and GuC print macros.

## Integration Points
GuC RC is tied to GuC submission and UC power management setup. Higher-level UC init/teardown code calls enable/disable based on `intel_uc_uses_guc_rc()`.

## Risks
Calling control before GuC readiness returns `-EINVAL`; calling on unsupported configurations returns `-EOPNOTSUPP`. Firmware action failures leave RC mode unchanged and may affect runtime power behavior.

## Test/Build Signals
Build coverage validates action constants and helper prototypes. Runtime signals include "RC enabled/disabled" info logs or probe errors on failed GuC control actions.
