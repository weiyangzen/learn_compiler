# Research: sources/linux/net/wireless/ethtool.c

## Purpose
Supplies cfg80211's ethtool driver information callback for wireless netdevices.

## Important APIs/Data Structures
The exported function is `cfg80211_get_drvinfo(struct net_device *dev, struct ethtool_drvinfo *info)`. It reads `dev->ieee80211_ptr`, `struct wireless_dev`, `struct wiphy`, and the underlying `struct device` returned by `wiphy_dev()`.

## Control Flow
The function copies the backing device driver's name into `info->driver` or uses `"N/A"` when no driver is attached. It sets `info->version` to the running kernel release via `init_utsname()->release`. It copies `wiphy->fw_version` when present, otherwise `"N/A"`, and sets `info->bus_info` from the physical device name.

## Dependencies
Depends on ethtool structures through cfg80211 headers, `linux/utsname.h`, `core.h`, and wiphy device helpers. Uses `strscpy()` for bounded string copies.

## Integration Points
Called by cfg80211-compatible wireless netdevice ethtool ops to report driver, kernel, firmware, and bus identifiers to userspace tools.

## Risks
Assumes `dev->ieee80211_ptr` and its wiphy are valid for the netdevice using this callback. It reports kernel release as the driver version rather than a driver-specific version. Missing `fw_version` or backing driver degrades to `"N/A"`.

## Test/Build Signals
Built into `cfg80211.o`. Runtime validation is `ethtool -i` on cfg80211 wireless interfaces, including devices with and without firmware version strings and with normal physical device driver binding.
