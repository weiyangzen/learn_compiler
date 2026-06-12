# Research: sources/linux/drivers/net/phy/realtek/realtek_hwmon.c

## Purpose
`realtek_hwmon.c` adds optional hwmon temperature reporting for RTL822x Realtek PHYs. It reads the PHY's vendor temperature registers and registers a hwmon device exposing current and maximum/threshold temperature attributes.

## Important APIs/Data Structures
- `RTL822X_VND2_TSALRM`, `RTL822X_VND2_TSRR`, and `RTL822X_VND2_TSSR` are vendor MMD2 temperature alarm/status registers.
- `rtl822x_hwmon_get_temp()` converts a signed 10-bit half-degree raw value into millidegrees Celsius.
- `rtl822x_hwmon_read()` implements hwmon reads for `hwmon_temp_input` and `hwmon_temp_max`.
- `rtl822x_hwmon_ops`, `rtl822x_hwmon_info`, and `rtl822x_hwmon_chip_info` describe visible read-only temperature channels.
- `rtl822x_hwmon_init()` clears over-temperature alarm bits and registers the hwmon device with devres.

## Control Flow
Initialization receives a `phy_device`, clears the over-temperature alarm bits in the vendor MMD2 alarm register, then calls `devm_hwmon_device_register_with_info()` with the PHY device as driver data. A hwmon read recovers the PHY from `dev_get_drvdata()`, reads the current or threshold register, extracts the raw temperature bits, converts to millidegrees, and returns the value.

## Dependencies
- Depends on the kernel HWMON subsystem and phylib MMD register accessors.
- Includes the local `realtek.h` declaration.
- Build inclusion is controlled by `CONFIG_REALTEK_PHY_HWMON`.

## Integration Points
- Called by the Realtek main driver for RTL822x devices when hwmon support is enabled.
- Exposes standard hwmon temperature attributes to userspace through the hwmon core.
- Uses the PHY MDIO device for managed registration lifetime.

## Risks
- `rtl822x_hwmon_read()` masks the current temperature read but does not explicitly check for negative `phy_read_mmd()` errors before conversion; a failed read can be converted into a plausible value.
- Temperature conversion assumes signed 10-bit, 0.5 degree C units.
- The max attribute is described as the chip speed-reduction threshold, not necessarily a writable policy limit.

## Test/Build Signals
- Build requires `CONFIG_REALTEK_PHY_HWMON` with compatible HWMON linkage.
- Runtime checks should verify hwmon device creation, readable `temp1_input` and `temp1_max`, correct signed negative-temperature conversion, and alarm reset behavior on RTL822x hardware.
