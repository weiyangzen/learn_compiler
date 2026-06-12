# Research: sources/linux/drivers/platform/chrome/chromeos_privacy_screen.c

## Purpose
This file implements the ChromeOS ACPI privacy-screen provider. It registers a DRM privacy-screen device backed by ACPI `_DSM` calls on matching ChromeOS systems.

## Important APIs/Data Structures
The driver defines the privacy-screen DSM GUID, revision, and function ids for get status, enable, and disable. `chromeos_privacy_screen_ops` supplies `get_hw_state` and `set_sw_state` callbacks for the DRM privacy-screen framework.

## Control Flow
Probe registers a `drm_privacy_screen` with the platform device as driver data. `get_hw_state` evaluates the ACPI DSM status function and maps integer results to enabled or disabled hardware/software states. `set_sw_state` evaluates the enable or disable DSM function, updates cached states, and returns errors for invalid states or failed ACPI calls. Remove unregisters the privacy screen.

## Dependencies
The driver depends on ACPI, platform devices, DRM, and `DRM_PRIVACY_SCREEN`, which Kconfig selects.

## Integration Points
It binds to ACPI ID `GOOG0010`. The DRM display driver can defer until this provider registers and then route privacy-screen control through the DRM privacy-screen framework.

## Risks
The driver trusts DSM success object presence more than object contents for enable/disable; it updates state when any object is returned. If firmware returns unexpected values, state may be wrong or errors may only be logged. The Kconfig help suggests built-in use to avoid DRM probe deferral issues.

## Test/Build Signals
Build is controlled by `CONFIG_CHROMEOS_PRIVACY_SCREEN`. Runtime signals are ACPI binding, successful DRM privacy-screen registration, correct `_DSM` status reads, and working enable/disable transitions.
