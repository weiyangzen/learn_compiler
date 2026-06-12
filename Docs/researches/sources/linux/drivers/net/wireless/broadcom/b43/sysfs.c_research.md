# Research: sources/linux/drivers/net/wireless/broadcom/b43/sysfs.c

## Purpose
`sysfs.c` exposes a b43 sysfs attribute for controlling and inspecting interference mitigation. It restricts access to administrative users and delegates actual mitigation changes to PHY operations.

## Important APIs/Data Structures
- `get_integer()` copies up to 10 bytes from a sysfs write buffer into a local string and parses it with `simple_strtol()`.
- `b43_attr_interfmode_show()` formats the current G-PHY interference mode.
- `b43_attr_interfmode_store()` parses requested mode values and calls `wldev->phy.ops->interf_mitigation()` when available.
- `DEVICE_ATTR(interference, 0644, ...)` creates the `interference` sysfs attribute.
- Public registration APIs are `b43_sysfs_register()` and `b43_sysfs_unregister()`.

## Control Flow
Show first checks `CAP_NET_ADMIN`, locks `wldev->wl->mutex`, verifies the PHY type is G, maps `wldev->phy.g->interfmode` to a human-readable string, unlocks, and returns the emitted byte count.

Store checks `CAP_NET_ADMIN`, parses an integer, maps values 0 through 3 to `B43_INTERFMODE_*` constants, locks the b43 mutex, calls the PHY mitigation op if present, unlocks, and returns either an error or the original write count.

Register asserts the device is initialized and creates the sysfs file on `wldev->dev->dev`; unregister removes it.

## Dependencies
- Kernel capability support for `capable(CAP_NET_ADMIN)`.
- Kernel sysfs/device APIs for `DEVICE_ATTR`, `device_create_file()`, `device_remove_file()`, and `sysfs_emit()`.
- b43 core headers for `dev_to_b43_wldev()`, state, logging, warning, and interference mode constants.
- `phy_common.h` supplies PHY operation contracts.

## Integration Points
- Device initialization calls `b43_sysfs_register()` after reaching `B43_STAT_INITIALIZED`.
- Device teardown calls `b43_sysfs_unregister()`.
- PHY implementations provide the optional `interf_mitigation` callback and maintain current G-PHY `interfmode`.

## Risks
- The show path only supports G-PHY and returns `-ENOSYS` otherwise.
- Store accepts mode 3 (`B43_INTERFMODE_AUTOWLAN`) even though show only prints modes 0 through 2; unsupported modes depend on PHY callback behavior.
- `get_integer()` uses `simple_strtol()` and ignores trailing text, so sysfs writes with extra characters can still parse.
- All operations rely on `wldev->wl->mutex` for consistent PHY state.

## Test/Build Signals
- Compilation validates sysfs, capability, and b43 PHY symbols.
- Runtime signals include the presence of the `interference` sysfs file after registration, `-EPERM` for non-admin access, `-ENOSYS` on non-G PHY show, and successful mode changes when the PHY callback supports them.
