# Research: sources/linux/drivers/gpu/drm/msm/dsi/dsi.c

## Purpose

`dsi.c` is the platform-driver and component-entry layer for Qualcomm MSM DSI controllers. It allocates the per-controller `struct msm_dsi`, initializes the DSI host and PHY, registers with the DSI manager, binds the controller into MSM KMS, handles platform driver registration, starts modeset initialization, and exposes convenience queries for command mode, DSC, wide bus, and snapshots.

## Important APIs/Data Structures

- `struct msm_dsi` is allocated here and populated with platform device, id, host, PHY, PHY device reference, next bridge, DRM device, and TE source.
- Public query helpers are `msm_dsi_is_cmd_mode()`, `msm_dsi_get_dsc_config()`, and `msm_dsi_wide_bus_enabled()`.
- `dsi_init()` creates the DSI object, initializes the host, acquires the PHY from the `phys` phandle, and registers with the manager.
- `dsi_bind()` and `dsi_unbind()` implement Linux component binding.
- `msm_dsi_register()` and `msm_dsi_unregister()` register/unregister both the DSI PHY driver family and the DSI platform driver.
- `msm_dsi_modeset_init()` wires the host and manager bridge/connector into DRM modesetting.

## Control Flow

Probe calls `dsi_init()`. Host initialization runs first so the controller can be identified and register-mapped. Then `dsi_get_phy()` resolves the PHY platform device from the `phys` phandle and handles probe deferral until the PHY driver is ready. Finally the object is registered with `dsi_manager`, which may register one or both MIPI DSI hosts depending on bonded DSI state.

When a MIPI DSI device attaches to the host, the host calls `dsi_dev_attach()`, adding this platform device as a component. Component bind finds the downstream bridge unless this controller is the non-master secondary link in a bonded pair, then publishes the DSI pointer in `priv->kms->dsi[id]`. Modeset initialization initializes the host's DRM resources, skips connector creation for a bonded slave, and asks the manager to create the bridge connector for standalone or master links.

Remove and failed initialization funnel through `dsi_destroy()`, which unregisters from the manager, releases the PHY device reference, destroys the host, and clears platform driver data. Runtime PM callbacks are delegated to host functions through `dsi_pm_ops`.

## Dependencies

This file depends on OF platform and phandle APIs, DRM bridge lookup, component framework, MSM KMS private state, DSI host APIs, DSI manager APIs, and DSI PHY registration/helpers declared in `dsi.h`.

## Integration Points

- `dsi_host.c` initializes the controller host, exposes mode/DSC/wide-bus/snapshot helpers, and calls `dsi_dev_attach()` from MIPI host attach.
- `dsi_manager.c` owns global DSI coordination, bonded-link policy, bridge creation, power sequencing, and command synchronization.
- DSI PHY drivers provide the `platform_get_drvdata()` object referenced through `phys`.
- MSM KMS discovers active DSI controllers through `priv->kms->dsi[]`.
- Downstream panels/bridges are discovered through output port bridge lookup in component bind.

## Risks

- Probe deferral around PHY availability is intentional; treating `-EPROBE_DEFER` as fatal would break normal boot ordering.
- Component bind skips `next_bridge` only for the secondary bonded DSI host, so incorrect bonded/master state can create duplicate or missing bridge chains.
- `dsi_dev_probe()` returns success for `-ENODEV` to allow unconnected DSI ports; callers must distinguish absent ports from failed initialization.
- `dsi_destroy()` must release the PHY device reference exactly once after `of_find_device_by_node()`.

## Test/Build Signals

- Build coverage checks platform driver, component ops, runtime PM hooks, and host/manager/PHY declarations.
- Probe logs should show host initialization, PHY acquisition, and manager registration for each present DSI controller.
- Bonded DSI tests should show only the master creating the external bridge/connector while both hosts are registered.
- Modeset init should allocate TX buffers through the host and create a connector for standalone/master controllers.
- Snapshot calls should dump both host and PHY state.
