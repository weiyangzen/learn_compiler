# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-drv.c

## Purpose
This file is the DCSS platform driver entry point, creating the DCSS core device, attaching KMS, handling remove/shutdown, and providing SoC type data.

## Important APIs/Data Structures
- `struct dcss_drv`: stores the `dcss_dev` and KMS device pointers for one platform device.
- Lookup helpers `dcss_drv_dev_to_dcss()` and `dcss_drv_dev_to_drm()` expose driver data to submodules and PM code.
- `dcss_types[]` defines i.MX8MQ submodule offsets.
- `dcss_platform_driver` registers probe, remove, shutdown, OF match table, and PM ops.

## Control Flow
Probe verifies an OF node, reads the remote endpoint to determine HDMI versus DSI output, allocates driver state, creates the DCSS device, stores driver data, and attaches KMS. On KMS attach failure it destroys the DCSS device. Remove detaches KMS and destroys DCSS. Shutdown asks KMS to shut down display state.

## Dependencies
- Linux platform, OF graph, module, and allocation helpers.
- DRM module/platform helper and OF helper headers.
- DCSS core and KMS APIs.

## Integration Points
- This is the module-level platform driver for compatible `nxp,imx8mq-dcss` devices.
- PM callbacks come from `dcss_dev_pm_ops` in `dcss-dev.c`.
- KMS attach/detach/shutdown are implemented in DCSS KMS files outside this work item.

## Risks
- Probe fails if the remote endpoint is absent, so device-tree graph completeness is required.
- Output type detection only checks for `fsl,imx8mq-nwl-dsi`; other non-HDMI outputs may be misclassified.
- KMS and core device teardown order must remain paired with probe order.

## Test/Build Signals
- Probe errors identify missing OF graph, DCSS create failure, or KMS attach failure.
- Module loading against `nxp,imx8mq-dcss` validates OF match and type data.
