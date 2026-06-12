# Research: sources/linux/include/linux/dio.h

## Purpose
This header describes the HP 300 DIO and DIO-II bus interface, including device IDs, address layout, bus/driver structures, and helper macros for legacy m68k hardware.

## Important APIs/Data Structures
`struct dio_dev` represents a DIO device with embedded `struct device`, bus pointer, ID, select code, I/O address, resource, and IRQ. `struct dio_bus` identifies the bus. `struct dio_device_id` and `struct dio_driver` provide driver matching, probe, and remove callbacks. Macros define address offsets, physical ranges, select-code rules, encoded IDs, and many known HP device IDs.

## Control Flow
Platform enumeration identifies DIO select codes, reads primary and optional secondary IDs from fixed offsets, creates `dio_dev` objects, and matches them to `dio_driver.id_table`. Drivers register through `dio_register_driver()` and release through `dio_unregister_driver()`.

## Dependencies
The header depends on the Linux driver model, resource management, HP 300 model definitions, and low-level I/O accessors such as `in_8()`.

## Integration Points
It connects legacy HP bus enumeration to ordinary kernel device drivers. Resource helpers wrap `request_mem_region()` and `release_mem_region()`, and `dio_get_drvdata()`/`dio_set_drvdata()` use the embedded device private data.

## Risks
The bus uses hard-coded address windows and select-code calculations; incorrect ID or size handling can map the wrong device space. Some devices require secondary ID disambiguation.

## Test/Build Signals
Build coverage is mainly architecture-specific. Runtime signals include correct sysfs files from `dio_create_sysfs_dev_files()`, successful matching for known IDs, and clean request/release of DIO memory resources.
