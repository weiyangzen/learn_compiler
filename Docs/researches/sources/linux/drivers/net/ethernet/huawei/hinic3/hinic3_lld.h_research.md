# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_lld.h

## Purpose
Declares the public lower-layer driver interface used by the NIC service module and auxiliary devices.

## Important APIs/Data Structures
Defines `HINIC3_NIC_DRV_NAME` as `"hinic3"`. Declares module-level PCI driver init/exit, auxiliary event register/unregister, and `hinic3_adev_get_hwdev()` for service drivers to recover the core hardware device from an auxiliary device.

## Control Flow
The NIC module calls `hinic3_lld_init()` before registering its auxiliary driver and calls `hinic3_lld_exit()` after unregistering it. During auxiliary probe, service code obtains `hwdev` and registers an event callback; remove unregisters the callback.

## Dependencies
Includes Linux auxiliary bus and forward-declares `struct hinic3_event_info`. Implementations depend on `hinic3_lld.c` and `hinic3_hwdev.h`.

## Integration Points
`hinic3_main.c` uses every declared API. Ettool uses the driver name macro for `ethtool_drvinfo`.

## Risks
Event callbacks are raw function pointers owned by auxiliary service drivers; callers must unregister before service state is freed. The driver name macro participates in PCI and auxiliary device matching, so name changes must be coordinated.

## Test/Build Signals
Build verifies auxiliary callback types. Runtime evidence is successful PCI registration and NIC auxiliary probe matching `hinic3.nic`.
