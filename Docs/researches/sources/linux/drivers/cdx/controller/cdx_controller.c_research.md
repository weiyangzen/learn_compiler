# Research: sources/linux/drivers/cdx/controller/cdx_controller.c

## Purpose
This file implements the AMD Versal-net CDX host controller platform driver. It binds the generic CDX bus core to firmware-backed MCDI operations and starts device enumeration once the RPMsg transport is live.

## Important APIs/data structures
- `struct cdx_ops cdx_ops`: controller callback table exposed to the bus core for bus enable/disable, scan, and per-device configuration.
- `struct cdx_mcdi_ops mcdi_ops`: MCDI transport callback table; request sending is delegated to RPMsg.
- `xlnx_cdx_probe()` / `xlnx_cdx_remove()`: platform driver lifecycle.
- `cdx_scan_devices()`: firmware enumeration loop that creates bus nodes and endpoint devices.
- `cdx_configure_device()`: translates bus-core configuration requests into MCDI helpers.

## Control flow
- Probe allocates `struct cdx_mcdi`, initializes the MCDI engine, allocates `struct cdx_controller`, creates an MSI domain when available, and then sets up RPMsg transport.
- RPMsg setup is asynchronous; final controller registration is deferred until `cdx_rpmsg_post_probe()` is invoked from the RPMsg side.
- `cdx_rpmsg_post_probe()` registers the controller with the bus core, which immediately calls `scan()`.
- `cdx_scan_devices()` asks firmware for bus count, publishes each logical bus with `cdx_bus_add()`, asks for device counts, fetches `cdx_dev_params` for each device, and adds endpoints with `cdx_device_add()`.
- Device reset, bus mastering, MSI message writes, and MSI enable/disable calls flow from bus-core helpers into `cdx_configure_device()`, then into `mcdi_functions.c`.

## Dependencies
- Platform bus, device tree matching, and `linux/cdx/cdx_bus.h`.
- `cdx.h` exports from the CDX bus core.
- `mcdi.c` for the generic command engine and `mcdi_functions.c` for command-specific helpers.
- `cdx_rpmsg.c` for remoteproc/RPMsg transport startup.

## Integration points
- Serves as the only controller implementation in this subset for the generic `cdx` bus.
- Exposes MSI services by creating an MSI domain and wiring `dev_configure` to `cdx_msi.c`.
- Integrates with firmware through MCDI commands carried over RPMsg.

## Risks
- Device enumeration happens only after RPMsg endpoint creation and scheduled work; ordering bugs in the transport can leave the controller probed but unregistered.
- `xlnx_cdx_probe()` treats MSI domain creation failure as fatal when generic MSI support is compiled in, which makes MSI infrastructure mandatory on that path.
- The scan loop continues on many per-bus/per-device failures, so partial enumeration is expected and may hide incomplete hardware visibility.

## Test/build signals
- Built when `CONFIG_CDX_CONTROLLER` is enabled.
- Runtime success signals are platform probe, successful MCDI init, MSI domain creation, RPMsg registration, controller registration, and subsequent device creation logs.
- There are no local tests; practical verification is DT-based probe and successful enumeration of CDX devices under the `cdx` bus.
