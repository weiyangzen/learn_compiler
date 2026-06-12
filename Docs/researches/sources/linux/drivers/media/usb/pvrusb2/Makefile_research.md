# Research: sources/linux/drivers/media/usb/pvrusb2/Makefile

## Purpose
Defines the object composition and include paths for the monolithic `pvrusb2` driver.

## Important APIs/Data Structures
- Conditional variables `obj-pvrusb2-sysfs-*`, `obj-pvrusb2-debugifc-*`, and `obj-pvrusb2-dvb-*` include optional modules.
- `pvrusb2-objs` lists core I2C, audio/video, encoder, EEPROM, hardware, V4L2, control, standard, device attribute, context, IO, and chip routing objects.
- `ccflags-y` adds tuner and DVB frontend include directories.

## Control Flow
kbuild expands `pvrusb2-objs` with optional objects based on Kconfig booleans, then links all enabled objects into `pvrusb2.o`.

## Dependencies
Relies on Kconfig-selected media chip drivers, tuner headers, DVB frontend headers, and the core Linux media/USB/I2C infrastructure.

## Integration Points
This file is the central build integration point for all PVRUSB2 modules, including many files not in this work item. It ensures selected reports' objects are linked with the rest of the driver.

## Risks
Because the driver is assembled from many tightly coupled objects, missing an optional object or include path can cause unresolved symbols or missing frontend declarations. Conditional object variable naming must match the Kconfig symbols exactly.

## Test/Build Signals
Successful builds under combinations of `VIDEO_PVRUSB2_SYSFS`, `VIDEO_PVRUSB2_DVB`, and `VIDEO_PVRUSB2_DEBUGIFC` validate the object list and include paths.
