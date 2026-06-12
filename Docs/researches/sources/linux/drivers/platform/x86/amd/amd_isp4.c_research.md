# Research: sources/linux/drivers/platform/x86/amd/amd_isp4.c

## Purpose
`amd_isp4.c` fills missing firmware-node graph data for AMD ISP4 camera platforms and instantiates a known I2C sensor client when the ISP I2C adapter appears.

## Important APIs/Data Structures
`struct amdisp_platform_info` carries sensor `i2c_board_info` and software-node groups. `struct amdisp_platform` stores selected platform data, the board info copy, I2C bus notifier, created client, and mutex. The file defines a fixed software-node graph for `amd_camera`, ISP4 ports, I2C1, and OV05C10 endpoint properties including remote endpoints, data lanes, link frequency, and clocks.

## Control Flow
Probe gets ACPI match data, allocates platform state, initializes a mutex, copies I2C board info, registers software nodes, installs an I2C bus notifier, attaches the root software node to the ACPI companion, and scans existing I2C adapters. Adapter add notifications create the sensor client once on the adapter named `AMDISP_I2C_ADAP_NAME`; client removal notifications clear the stored pointer. Remove unregisters the notifier, unregisters the client, and unregisters the software-node group.

## Dependencies
It depends on ACPI device matching, I2C core bus notifications, software node/property APIs, mutex cleanup helpers, and AMD ISP4 adapter naming from `linux/soc/amd/isp4_misc.h`.

## Integration Points
The driver integrates the ACPI-enumerated sensor HID `OMNI5C10` with V4L2-style endpoint graph consumers and the I2C sensor driver for `ov05c10`.

## Risks
The software-node index `src->swnodes[6]` is positional and fragile. The adapter match is name-based, so adapter naming changes prevent client creation. The fixed graph supports only the encoded OV05C10 topology.

## Test/Build Signals
Build requires I2C, ACPI, x86_64, and property/software-node APIs. Runtime signals include node registration success, one I2C client creation on the ISP adapter, V4L2 fwnode parsing of remote endpoints, and clean remove without a stale I2C client.
