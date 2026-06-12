# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_csi2_bridge.c

## Purpose
This file builds and parses firmware-node topology for ACPI-described AtomISP sensors. It bridges older ACPI/DSM/DMI camera descriptions into V4L2 fwnode endpoints, configures platform clock/GPIO details, and wires asynchronous sensor subdevices into the AtomISP media graph.

## Important APIs/Data Structures
`struct atomisp_sensor_config` stores default lane count and VCM presence for known ACPI IDs. `struct gmin_cfg_var` describes DMI override key/value entries. `struct sensor_async_subdev` extends `struct v4l2_async_connection` with an AtomISP camera port.

Important functions are `atomisp_csi2_bridge_init` and `atomisp_csi2_bridge_parse_firmware`. Internal helpers parse `_DSM` key/value packages, DMI overrides, `_PR0` PMC clock references, set PMC clock frequency, infer CSI port, add INT3472-style GPIO mappings, and optionally discover VCM type.

The async notifier callbacks are `atomisp_notifier_bound`, `atomisp_notifier_unbind`, and `atomisp_notifier_complete`.

## Control Flow
Bridge initialization is intentionally one-shot. If the AtomISP device already has a secondary fwnode, initialization exits early; otherwise it calls `ipu_bridge_init` with `atomisp_csi2_parse_sensor_fwnode`. Successful bridge-created nodes are intentionally left attached after module unload.

Sensor parsing starts with defaults from `atomisp_sensor_configs`, then finds the PMC clock via ACPI `_PR0`, sets it to 19.2 MHz, derives or overrides the CSI port, reads lane count, installs GPIO mappings through INT3472 discrete parsing, fills mclk speed, rotation, and front/back orientation, and optionally records VCM type.

Firmware parsing initializes a V4L2 async notifier, walks AtomISP firmware graph endpoints by port, parses each CSI-2 endpoint, stores the number of data lanes by MIPI port, adds the remote sensor fwnode to the notifier, and remembers the AtomISP port in `sensor_async_subdev`.

When a sensor binds, the callback validates the port, ensures only one sensor is attached per port, instantiates any VCM, and stores the sensor subdev pointer. Completion calls `atomisp_register_device_nodes`.

## Dependencies
This file depends on ACPI, DMI, clock framework, INT3472 GPIO mapping support, `media/ipu-bridge.h`, V4L2 fwnode and async APIs, and AtomISP helpers for port conversion and device-node registration.

## Integration Points
`atomisp_mipi_csi2_init` invokes bridge initialization. AtomISP probe code calls firmware parsing before registering async notifiers. Bound sensor subdevs populate `isp->sensor_subdevs`, while endpoint lane counts populate `isp->sensor_lanes`; both are used later by media graph setup and input selection.

## Risks
The code intentionally leaks bridge data on success, which is acceptable only because initialization is designed as a once-per-boot firmware graph construction step. ACPI and DMI overrides can disagree with actual hardware, so incorrect `CsiPort` or `CsiLanes` values will break streaming. PMC clock discovery is heuristic and platform-specific. GPIO mapping reuses INT3472 structures with a faux device, so ownership and lifetime assumptions must remain aligned with that helper. Error paths must release fwnode handles exactly once.

## Test/Build Signals
Build requires `CONFIG_IPU_BRIDGE`, V4L2 fwnode, ACPI, clock, and INT3472 interfaces. Runtime signals include bridge node creation, correct DMI/DSM override logging, successful PMC clock rate setting, populated media graph endpoints, async notifier binding, VCM instantiation when enabled, and final `atomisp_register_device_nodes` completion.
