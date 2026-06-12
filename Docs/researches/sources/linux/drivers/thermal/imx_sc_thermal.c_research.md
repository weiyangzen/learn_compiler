# Research: sources/linux/drivers/thermal/imx_sc_thermal.c

## Purpose
This driver exposes thermal sensors provided by the NXP i.MX System Controller firmware. It retrieves temperatures through SCU RPC calls rather than direct MMIO access.

## Important APIs/Data Structures
`struct imx_sc_sensor` stores a thermal zone and SCU resource id. Packed request/response structures model the `IMX_SC_MISC_FUNC_GET_TEMP` RPC payload. A global `thermal_ipc_handle` stores the SCU IPC connection.

## Control Flow
Probe obtains the SCU IPC handle, reads the matched resource-id list, and iterates until the sentinel `-1`. For each resource it allocates a sensor and registers a thermal-of zone using the resource id as the sensor id. Missing thermal-zone descriptions (`-ENODEV`) are skipped. Temperature reads build an RPC message, call `imx_scu_call_rpc()`, and convert Celsius/tenths to millicelsius.

## Dependencies
The file depends on i.MX SCU firmware APIs, DT firmware resource IDs, platform devices, OF matching, thermal-of registration, and hwmon helper integration.

## Integration Points
The compatible string is `"fsl,imx-sc-thermal"`. The built-in resource list includes system, PMIC, AP, GPU, and DRC sensors, while DT decides which zones actually exist.

## Risks
Firmware availability and RPC correctness are mandatory. The global IPC handle is shared across all sensors. Skipping `-ENODEV` makes partial thermal-zone descriptions valid, but can hide missing policy for an intended sensor.

## Test/Build Signals
Build with i.MX SCU firmware support and thermal framework. Runtime signals include successful `imx_scu_get_handle()`, zone creation for described resources, working hwmon sysfs, and nonzero RPC temperature responses.
