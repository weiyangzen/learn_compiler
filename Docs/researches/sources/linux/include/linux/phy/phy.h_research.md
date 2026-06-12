# Research: sources/linux/include/linux/phy/phy.h

## Purpose
`linux/phy/phy.h` defines the generic, non-Ethernet-specific PHY framework used by many subsystems to acquire, initialize, configure, power, reset, and release physical-layer blocks.

## Important APIs/Data Structures
- `enum phy_mode` covers USB host/device/OTG variants, UFS, PCIe, Ethernet, MIPI D-PHY, SATA, LVDS, DP, and HDMI.
- `enum phy_media` and `enum phy_ufs_state` model optional media and UFS state notifications.
- `union phy_configure_opts` wraps MIPI D-PHY, DisplayPort, LVDS, and HDMI option structures.
- `struct phy_ops` is the provider callback table for `init`, `exit`, power, mode/media/speed, configure/validate, reset, calibrate, connect/disconnect, state notification, release, and module ownership.
- `struct phy` is the framework device object, with provider ops, locking, init/power reference counts, attributes, regulator, and debugfs state.
- `struct phy_provider` and `struct phy_lookup` model provider registration and consumer lookup associations.
- APIs include runtime PM helpers, `phy_init()`, `phy_exit()`, `phy_power_on()`, `phy_power_off()`, `phy_set_mode_ext()`, `phy_set_media()`, `phy_set_speed()`, `phy_configure()`, `phy_validate()`, `phy_reset()`, `phy_calibrate()`, `phy_get()`/`devm_phy_get()` variants, OF lookup helpers, provider registration, `phy_create()`, `phy_destroy()`, and lookup creation/removal.

## Control Flow
Providers create `struct phy` instances with `phy_create()` or `devm_phy_create()`, register an OF provider or lookup table, and implement `phy_ops`. Consumers obtain a PHY by device/connection ID or OF phandle, initialize it, configure mode-specific options, power it on, use the attached controller, then power off, exit, and release it. The framework tracks nested init and power users through counters protected by the PHY mutex.

## Dependencies
The header depends on device core, OF, runtime PM, regulator consumer APIs, error-pointer helpers, and mode-specific option headers for DP, HDMI, LVDS, and MIPI D-PHY. The implementation is gated by `CONFIG_GENERIC_PHY`; disabled builds provide stubs that often succeed for `NULL` optional PHYs and return `-ENOSYS` or `-ENODEV` for real PHYs.

## Integration Points
It is used by USB, PCIe, SATA, UFS, display, camera, Ethernet SerDes, and SoC-specific PHY providers. It integrates firmware phandle lookup, devres lifetime management, module ownership, regulator power, runtime PM, and provider-specific configuration.

## Risks
Consumers must distinguish mandatory and optional PHYs and handle disabled-framework stubs correctly. Provider callbacks may sleep and must be called in suitable contexts. Init/power reference counting protects shared PHY use, so bypassing the framework or mismatching calls can leave hardware powered or uninitialized. Mode-specific options in the union require the caller and provider to agree on `enum phy_mode`.

## Test/Build Signals
Build coverage should include `CONFIG_GENERIC_PHY` enabled and disabled, plus users of each mode-specific option union member. Runtime signals include successful provider registration, consumer lookup, balanced init/power counts, suspend/resume, and controller link bring-up for USB/PCIe/display/UFS/SATA users.
