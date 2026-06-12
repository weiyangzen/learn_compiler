# Research: sources/linux/drivers/media/pci/intel/ipu-bridge.c

## Purpose
`ipu-bridge.c` is a helper library that creates firmware-node graph information for Intel IPU camera systems whose ACPI tables describe sensors in Windows-oriented ways. It discovers supported ACPI camera sensors, parses sensor metadata, builds software nodes for sensors, IPU endpoints, optional IVSC/MEI CSI bridges, and VCM focus devices, and attaches those nodes to devices so V4L2 fwnode parsing works.

## Important APIs/Data Structures
Important tables include `ipu_supported_sensors[]`, DMI upside-down sensor overrides, property-name constants, supported VCM types, and IVSC ACPI IDs. Exported APIs are `ipu_bridge_parse_ssdb`, `ipu_bridge_instantiate_vcm`, and `ipu_bridge_init` in namespace `INTEL_IPU_BRIDGE`. Runtime types come from `<media/ipu-bridge.h>`: `struct ipu_bridge`, `struct ipu_sensor`, `struct ipu_sensor_ssdb`, software node indexes, and node helper macros.

## Control Flow
`ipu_bridge_init` serializes with a mutex, skips work if the IPU already has a fwnode graph, defers probe until any required IVSC CSI devices are ready, allocates a bridge, registers an IPU HID software node, initializes lane order, discovers sensors from `ipu_supported_sensors`, and attaches the IPU secondary fwnode. Sensor connection parses ACPI SSDB through the consumer-supplied parser, checks optional IVSC, creates property entries and software-node graph nodes, registers the group, attaches the sensor secondary fwnode, and optionally attaches IVSC secondary fwnode. VCM instantiation finds a `lens-focus` reference, checks for an existing I2C client, then queues work that powers the sensor, creates the I2C VCM device, and adds a runtime PM device link.

## Dependencies
The file depends on ACPI, DMI, I2C ACPI helpers, platform bus lookup, MEI CL bus naming, runtime PM, software node/property APIs, workqueues, and V4L2 fwnode constants.

## Integration Points
IPU drivers call `ipu_bridge_init` with a sensor-fwnode parser, commonly parsing SSDB with `ipu_bridge_parse_ssdb`. Sensor drivers can call `ipu_bridge_instantiate_vcm` after their fwnode is available. IVSC/MEI CSI devices are found through ACPI consumer relationships and device names. V4L2 async graph parsing consumes the created software nodes.

## Risks
The supported sensor list must stay aligned with actual sensor drivers and link-frequency requirements. SSDB parsing trusts ACPI buffer layout and only bounds lanes and VCM type. Secondary fwnodes are deliberately kept across module reload-like behavior, so ownership is subtle. Recursive `ipu_bridge_check_fwnode_graph` follows secondary fwnodes and assumes no cycle. IVSC readiness can cause probe deferral until platform/MEI devices appear.

## Test/Build Signals
Build requires `CONFIG_IPU_BRIDGE`, ACPI, I2C, and the media IPU bridge header. Runtime signals include logs for found supported sensors, connected camera count, VCM instantiation messages, successful CIO2/IPU graph parsing, and correct rotation/orientation/link-frequency properties exposed to sensor drivers.
