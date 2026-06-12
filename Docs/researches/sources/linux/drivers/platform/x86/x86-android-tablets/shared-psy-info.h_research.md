# Research: sources/linux/drivers/platform/x86/x86-android-tablets/shared-psy-info.h

## Purpose
This header declares shared power-supply and battery metadata used by x86-android-tablets board description files.

## Important APIs/Data Structures
It forward-declares `struct bq24190_platform_data`, `struct platform_device_info`, and `struct software_node`. It exports supplier arrays, fuel-gauge supply software nodes, generic LiPo battery node groups, `bq24190_pdata`, `bq24190_modules`, and `int3496_pdevs`.

## Control Flow
The header has no runtime control flow. Including board files use the declarations to populate `x86_dev_info` structures. The actual initialization is in `shared-psy-info.c`, and the shared tablet core later registers or instantiates the referenced objects.

## Dependencies
Consumers need the Linux software-node/property, platform-device, and bq24190 platform-data types in their compilation unit. The header intentionally uses forward declarations to keep dependency cost small.

## Integration Points
The contract connects `shared-psy-info.c` to board files such as `lenovo.c` and `other.c`, which attach these nodes to I2C board-info entries and module lists.

## Risks
Because the declarations are global constants shared by many boards, changing names or types can break multiple board descriptions. Supplier string arrays are consumed indirectly by power-supply drivers, so mismatches may only appear at runtime.

## Test/Build Signals
Builds should verify all declarations resolve and remain const-correct for users. Runtime validation belongs to the consumers: fuel-gauge supply links and INT3496 platform-device properties should appear on matched tablets.
