# Research: sources/linux/drivers/gpu/drm/tegra/hub.h

## Purpose
`hub.h` declares the display hub and shared-plane interfaces used by Tegra display controllers on newer SoCs with a central hub and reusable windowgroups.

## Important APIs/data structures
`struct tegra_windowgroup` tracks usecount, lock, index, parent host1x client, and reset. `struct tegra_shared_plane` extends `struct tegra_plane` with a windowgroup pointer. `struct tegra_display_hub` stores a DRM private object, host1x client, hub/display/DSC clocks, reset, head clocks, SoC data, and windowgroup array. `struct tegra_display_hub_state` stores atomic hub clock selection.

## Control flow
The header declares prepare/cleanup, shared-plane creation, and atomic check/commit hooks implemented in `hub.c`. It also defines IHUB register offsets used for hub display-fetch programming.

## Dependencies
It depends on DRM plane declarations and local `plane.h`. Implementations require host1x, clocks, resets, and Tegra DC types, which are forward declared where possible.

## Integration points
Display controllers use `tegra_shared_plane_create()` to instantiate planes. The global Tegra DRM device stores a `tegra_display_hub *` initialized by the hub host1x client. Atomic KMS paths call hub check/commit to coordinate display clocking across heads.

## Risks
The hub state carries raw clock pointers and rates that must remain valid across atomic state duplication and commit. Windowgroup parent pointers are assigned during plane creation and used for runtime PM, so orphaned or disabled DCs must be skipped carefully.

## Test/build signals
Build coverage comes from `hub.c` and DC code including this header. Runtime validation includes multi-head atomic commits, shared plane ownership, and hub prepare/cleanup without reset usecount underflow or clock-parent errors.
