# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_drvinfo.c

## Purpose
Registers optional hwmon temperature reporting for Atlantic devices. It exposes PHY and MAC temperature channels when firmware or hardware callbacks support them.

## Important APIs/Data Structures
When `CONFIG_HWMON` is reachable, `atl_temp_label` names two channels. `aq_hwmon_read` reads `hwmon_temp_input` from firmware `get_phy_temp`, firmware `get_mac_temp`, or hardware `hw_get_mac_temp`. `aq_hwmon_read_string` returns channel labels. `aq_hwmon_is_visible` hides unsupported channels. `aq_hwmon_ops`, `aq_hwmon_info`, and `aq_hwmon_chip_info` describe the hwmon device. `aq_drvinfo_init` registers the hwmon device through `devm_hwmon_device_register_with_info`. Without HWMON, it compiles to a stub returning success.

## Control Flow
Driver initialization calls `aq_drvinfo_init(ndev)`. The function obtains `aq_nic_s` from `netdev_priv`, registers a devm-managed hwmon device under the PCI device, and returns registration errors. Later hwmon reads dispatch by sensor type, attribute, and channel, then call the available firmware/hardware temperature operation.

## Dependencies
Depends on Linux hwmon APIs, device-managed resources, `aq_nic_s`, firmware operations, hardware operations, and PCI device ownership through `aq_nic->pdev`.

## Integration Points
Integrates Atlantic with `/sys/class/hwmon` style temperature monitoring. Firmware and hardware operation tables determine which channels appear.

## Risks
Callbacks may be absent per firmware/hardware generation, so visibility checks must stay aligned with read logic. Temperature units and callback semantics must match hwmon expectations. The stub path means builds without HWMON silently omit this user-visible feature.

## Test/Build Signals
Build with and without `CONFIG_HWMON`. Runtime signals include hwmon device registration, readable PHY/MAC temperature labels where supported, and `-EOPNOTSUPP` for unsupported channels without probe failure.
