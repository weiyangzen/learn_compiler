# Research: sources/linux/include/media/ipu-bridge.h

## Purpose
Defines the Intel IPU ACPI/software-node bridge data model and helper APIs for connecting ACPI-described camera sensors to V4L2 fwnode graphs.

## Important APIs/Data Structures
- IPU_* constants set HID, lane/port limits, and link-frequency limits.
- NODE_* and IPU_SENSOR_CONFIG() macros build software-node and sensor-config literals.
- enum ipu_sensor_swnodes indexes sensor, IPU, optional IVSC, and VCM software nodes.
- struct ipu_sensor_ssdb models the packed ACPI SSDB buffer.
- struct ipu_sensor and struct ipu_bridge store parsed ACPI data, software nodes, property entries, references, link/lane/clock/orientation data, and parser callback.
- ipu_bridge_init(), ipu_bridge_parse_ssdb(), and ipu_bridge_instantiate_vcm() are available when CONFIG_IPU_BRIDGE is enabled, with stubs otherwise.

## Control Flow
Bridge initialization parses ACPI sensor SSDB data, builds software nodes and endpoint references, optionally accounts for IVSC and VCM devices, and registers a fwnode topology that sensor and IPU drivers can consume.

## Dependencies
- linux/mod_devicetable.h, linux/property.h, linux/types.h
- media/v4l2-fwnode.h
- ACPI and software-node infrastructure.

## Integration Points
- Connects ACPI camera descriptions to V4L2 async/fwnode matching.
- Used by Intel IPU/IPU6 camera stacks to synthesize missing firmware graph information.

## Risks
- SSDB layout is packed and firmware-specific; field misinterpretation breaks lane, clock, or orientation properties.
- Software-node property arrays have fixed sizes and must be populated consistently.
- The disabled CONFIG_IPU_BRIDGE stub makes init appear successful while doing no bridge setup.

## Test/Build Signals
Build with and without CONFIG_IPU_BRIDGE. Runtime signals include parsed SSDB values, created software-node graph, sensor async binding, VCM instantiation, and correct lane/link-frequency properties.
