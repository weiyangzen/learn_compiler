# Research: sources/linux/sound/soc/sdca/sdca_function_device.c

## Purpose
This file manages SDCA function auxiliary devices. It creates one `auxiliary_device` per function descriptor discovered on a SoundWire SDCA slave and tears them down when the parent class driver is removed.

## Important APIs/Data Structures
`struct sdca_dev` wraps the auxiliary device and function data. `sdca_function_ida` assigns unique auxiliary IDs. Exported functions are `sdca_dev_register_functions()` and `sdca_dev_unregister_functions()`.

## Control Flow
`sdca_dev_register_functions()` loops over `slave->sdca_data.function[]`, allocates a wrapper, fills auxiliary name, parent, fwnode, release callback, and initial function descriptor, allocates an ID, calls `auxiliary_device_init()`, then `auxiliary_device_add()`. Unregister loops over stored `func_dev` pointers and performs delete/uninit. Release frees the ID and wrapper allocation.

## Dependencies
The code depends on auxiliary bus, ACPI/fwnode data stored in `sdca_function_desc`, SoundWire slave SDCA metadata, and SDCA public headers.

## Integration Points
The parent class driver calls registration from boot work. The `class_function_id_table` in `sdca_class_function.c` matches auxiliary names such as `snd_soc_sdca.<function-name>`.

## Risks
Partial registration failure returns immediately; previously added function devices rely on caller/devm cleanup to be unregistered. The auxiliary name comes directly from the function descriptor and must match driver ID table strings.

## Test/Build Signals
Runtime signals are unique auxiliary IDs, one child device per discovered function, matching class-function probes, and clean release path freeing IDA entries.
