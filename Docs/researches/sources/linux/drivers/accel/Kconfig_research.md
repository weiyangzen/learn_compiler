# Research: sources/linux/drivers/accel/Kconfig

## Purpose
This file defines the compute acceleration framework’s top-level Kconfig menu under DRM and sources vendor-specific accelerator driver configurations, including AMD XDNA.

## Important APIs/data structures
- `menuconfig DRM_ACCEL`: master enable for the compute acceleration framework.
- `source "drivers/accel/amdxdna/Kconfig"` plus additional vendor `source` lines.
- The outer `if DRM` guard.

## Control flow
Kconfig only evaluates this menu when `DRM` is enabled. Inside that scope, `menuconfig DRM_ACCEL` creates the user-visible “Compute Acceleration Framework” option. If enabled, subordinate vendor driver Kconfig files become relevant; AMD XDNA enters through the `source "drivers/accel/amdxdna/Kconfig"` line.

## Dependencies
- Depends on the global DRM configuration symbol.
- Delegates actual vendor driver definitions to subordinate Kconfig files.

## Integration points
- Connects the generic driver tree (`drivers/Kconfig`) to the accel subsystem.
- Provides the `CONFIG_DRM_ACCEL` symbol consumed by `drivers/Makefile`.
- Serves as the parent dependency for `CONFIG_DRM_ACCEL_AMDXDNA`.

## Risks
- Because the entire menu is nested under `if DRM`, non-DRM builds cannot even see accelerator options; that coupling is intentional but important.
- Removing or renaming a vendor `source` line effectively disconnects that driver from configuration.
- The help text establishes a user-space device-node contract (`/dev/accel*`); divergence elsewhere would be confusing.

## Test/build signals
- The key signal is that `DRM_ACCEL` must be enabled before the AMD XDNA option can appear or build.
- Kconfig UI validation is the practical test path here: the framework should show up only when DRM is enabled and should expose vendor entries beneath it.
