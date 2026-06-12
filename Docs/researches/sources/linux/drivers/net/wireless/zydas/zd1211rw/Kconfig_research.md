# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/Kconfig

## Purpose
This Kconfig file defines build-time configuration for the ZyDAS ZD1211/ZD1211B USB wireless driver and its optional debug logging. It turns the driver into a selectable tristate that depends on the USB and mac80211 stacks.

## Important APIs/Data Structures
- `config ZD1211RW` is a tristate prompt for `"ZyDAS ZD1211/ZD1211B USB-wireless support"`.
- `depends on USB && MAC80211` prevents enabling the driver without its bus and 802.11 soft-MAC dependencies.
- `select FW_LOADER` ensures firmware-loading support is available because the hardware needs external firmware.
- `config ZD1211RW_DEBUG` is a boolean debug option gated by `depends on ZD1211RW`.

## Control Flow
Kconfig exposes `ZD1211RW` when the parent vendor menu sources this file and the USB/mac80211 dependencies are satisfiable. Selecting it as built-in or module sets the build mode consumed by the Makefiles. Selecting `ZD1211RW_DEBUG` additionally enables debug compilation flags in the driver Makefile.

## Dependencies
- USB core support for the physical device bus.
- mac80211 for soft-MAC wireless operation.
- firmware loader support, selected by this symbol because firmware is required.
- The parent `zydas/Kconfig` vendor symbol controls visibility of this file's options.

## Integration Points
- `CONFIG_ZD1211RW` drives both `drivers/net/wireless/zydas/Makefile` directory traversal and `zd1211rw/Makefile` module-object construction.
- `CONFIG_ZD1211RW_DEBUG` maps to `-DDEBUG` in the child Makefile.
- The help text points maintainers/users to the firmware requirement, which is a runtime prerequisite beyond kernel build success.

## Risks
- `select FW_LOADER` is necessary for usable devices; removing it could produce a driver that builds but cannot request firmware in common configs.
- Debug logging is compile-time and can increase kernel log volume when enabled.
- The driver cannot be enabled for configurations that intentionally omit USB or mac80211, even if other wireless infrastructure is present.

## Test/Build Signals
- `CONFIG_ZD1211RW=m` should build a `zd1211rw` module from the child object list.
- `CONFIG_ZD1211RW=y` should link the object into the kernel when USB and mac80211 are built-in-compatible.
- Enabling `CONFIG_ZD1211RW_DEBUG=y` should add `-DDEBUG` to compilation of the driver objects.
- Runtime validation still needs the matching device firmware installed.
