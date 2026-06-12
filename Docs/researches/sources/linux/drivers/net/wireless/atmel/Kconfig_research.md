# Research: sources/linux/drivers/net/wireless/atmel/Kconfig

## Purpose

This Kconfig file adds the Atmel wireless driver menu and exposes the build option for Atmel at76c503, at76c505, and at76c505a USB wireless devices. It controls configurator visibility and the `CONFIG_AT76C50X_USB` symbol consumed by the local Makefile.

## Important APIs and Data Structures

- `config WLAN_VENDOR_ATMEL` is a boolean vendor gate titled "Atmel devices". It defaults to enabled so the configurator shows Atmel-specific driver choices unless the user disables the vendor group.
- `if WLAN_VENDOR_ATMEL` scopes the specific driver option under the vendor gate.
- `config AT76C50X_USB` is a tristate driver symbol titled "Atmel at76c503/at76c505/at76c505a USB cards".
- `AT76C50X_USB` depends on `MAC80211` and `USB`, and selects `FW_LOADER`.

## Control Flow

Kconfig evaluation first decides whether `WLAN_VENDOR_ATMEL` is visible/enabled. If it is disabled, the Atmel-specific driver prompt is skipped. If enabled, users can choose `AT76C50X_USB` as built-in, module, or disabled, subject to the `MAC80211 && USB` dependency expression.

Selecting `AT76C50X_USB` automatically enables firmware loader support through `select FW_LOADER`, because the driver needs firmware-loading infrastructure.

## Dependencies

The driver option requires the mac80211 stack and USB support. The file also depends on the broader wireless Kconfig hierarchy including this vendor Kconfig from the parent wireless driver configuration. The Makefile in the same directory depends on `CONFIG_AT76C50X_USB` being set by this Kconfig symbol.

## Integration Points

- Parent wireless Kconfig menus provide the context in which `WLAN_VENDOR_ATMEL` is displayed.
- `sources/linux/drivers/net/wireless/atmel/Makefile` uses `obj-$(CONFIG_AT76C50X_USB)` to include `at76c50x-usb.o`.
- Firmware loading integration is represented by `select FW_LOADER`.
- mac80211 and USB subsystems are build-time prerequisites for the driver.

## Risks

- The vendor gate defaulting to `y` affects menu visibility, not direct object inclusion. Misreading it as enabling the driver would overstate its build effect.
- `select FW_LOADER` bypasses dependency prompts for firmware loader support; this is conventional here but can hide why firmware support becomes enabled.
- If parent Kconfig files stop sourcing this file, neither the vendor gate nor `AT76C50X_USB` will be visible.
- If the driver source grows dependencies beyond `MAC80211 && USB`, this Kconfig must be updated or unsupported builds may be offered.

## Test and Build Signals

- Kconfig signal: with `WLAN_VENDOR_ATMEL=y`, `AT76C50X_USB` should appear only when `MAC80211` and `USB` are satisfiable.
- Build signal: setting `CONFIG_AT76C50X_USB=m` or `y` should cause the local Makefile to build `at76c50x-usb.o`.
- Configuration signal: enabling `AT76C50X_USB` should also enable `CONFIG_FW_LOADER`.
- There are no runtime tests in this file; validation is through menuconfig visibility and kernel build configuration output.
