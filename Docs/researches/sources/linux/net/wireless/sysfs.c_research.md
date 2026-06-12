# Research: sources/linux/net/wireless/sysfs.c

## Purpose
`sysfs.c` defines the cfg80211 `ieee80211` device class, exposing `/sys/class/ieee80211/<wiphy name>/` attributes and handling wiphy device release, suspend, resume, namespace mapping, and class registration.

## Important APIs/Data Structures
- `ieee80211_class` is the exported `struct class` with `.name`, `.dev_release`, `.dev_groups`, PM ops, namespace type, and namespace resolver.
- Sysfs read-only attributes are generated for `index`, `macaddress`, `address_mask`, `addresses`, and `name`.
- `dev_to_rdev()` maps `struct device` back to `struct cfg80211_registered_device` through `wiphy.dev`.
- PM helpers include `wiphy_suspend()`, `wiphy_resume()`, and `cfg80211_leave_all()` when `CONFIG_PM_SLEEP` is enabled.
- Public init/exit functions are `wiphy_sysfs_init()` and `wiphy_sysfs_exit()`.

## Control Flow
- Class registration installs `ieee80211_class`; registered wiphy devices then expose default attributes through `ieee80211_groups`.
- Attribute show methods read from `rdev->wiphy`: static format helpers expose index and addresses, while custom handlers format wiphy name and per-address lists.
- Device release calls `cfg80211_dev_free(rdev)`, making sysfs lifetime part of registered-device teardown.
- Suspend records `suspend_at`, takes RTNL, skips unregistered wiphys, optionally attempts WoWLAN driver suspend after draining wiphy work, and otherwise forces all wireless devices to leave active roles before a normal driver suspend.
- Resume ages BSS scan results by time spent suspended, takes RTNL/wiphy lock, invokes driver resume if available, clears suspended state, queues wiphy work, and shuts down all interfaces if resume fails.
- Namespace lookup returns the owning network namespace so sysfs class devices are namespace-aware.

## Dependencies
- Kernel device model and sysfs attribute macros from `linux/device.h`.
- cfg80211 core state from `core.h`, driver suspend/resume wrappers from `rdev-ops.h`, RTNL locking, workqueues, net namespaces, and cfg80211 scan aging from `scan.c`.
- Conditional PM support through `CONFIG_PM_SLEEP`.

## Integration Points
- Used during cfg80211 subsystem initialization/exit to register and unregister the sysfs class.
- Integrates with wiphy registration because each wiphy device belongs to this class.
- Suspend/resume integrates with cfg80211 work processing, driver PM callbacks, WoWLAN configuration, connection teardown through `cfg80211_leave()`, and scan cache aging through `cfg80211_bss_age()`.
- Network namespace integration connects sysfs device visibility to `wiphy_net(wiphy)`.

## Risks
- PM ordering is sensitive: cfg80211 must drain pending events/work before driver suspend, and RTNL/wiphy locks must avoid deadlocks with interface teardown.
- WoWLAN driver return semantics are non-obvious: `ret <= 0` exits early, while positive return falls back to leaving interfaces and normal suspend.
- Resume failure triggers shutdown of all interfaces; incorrect error propagation can cause disruptive interface teardown.
- Sysfs show methods use `sprintf()` into sysfs buffers; future attributes must stay bounded by sysfs conventions.

## Test/Build Signals
- Built with cfg80211 core. Suspend/resume code is included only with `CONFIG_PM_SLEEP`.
- Runtime signals include the presence of `/sys/class/ieee80211`, correct wiphy address/name attributes, successful class registration, and suspend/resume behavior with and without WoWLAN.
- No assigned KUnit test directly targets this file.
