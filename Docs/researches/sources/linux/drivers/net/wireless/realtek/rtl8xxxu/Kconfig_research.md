# Research: sources/linux/drivers/net/wireless/realtek/rtl8xxxu/Kconfig

## Purpose

`Kconfig` exposes the `rtl8xxxu` Realtek USB wireless driver to the Linux kernel configuration system. It defines the main build option for the driver and a secondary option for probing untested USB device IDs.

This file does not implement runtime behavior directly. Its purpose is to control whether the driver can be compiled and which device-detection surface is enabled in the compiled module.

## Important APIs/Data Structures

- `config RTL8XXXU` is a tristate option named "Realtek 802.11n USB wireless chips support". It allows the driver to be built into the kernel, built as module `rtl8xxxu`, or omitted.
- `depends on MAC80211 && USB` requires the mac80211 stack and USB subsystem before the driver can be selected.
- `depends on LEDS_CLASS` requires LED class support, matching the driver's LED integration hook.
- The help text documents supported families: RTL8723AU, RL8188CU, RTL8188RU, RTL8191CU, RTL8192CU, RTL8723BU, RTL8192EU, RTL8188FU, RTL8188EU, RTL8710BU/RTL8188GU, and RTL8192FU.
- `config RTL8XXXU_UNTESTED` is a bool option gated by `RTL8XXXU`. It enables detection of devices that are recognized by ID patterns or tables but not reported as tested.

## Control Flow

During kernel configuration, `RTL8XXXU` only becomes visible/selectable when its dependencies are met. If selected as `m`, the Makefile builds a module named `rtl8xxxu`; if selected as built-in, the object is linked into the kernel image through normal kbuild object selection.

`RTL8XXXU_UNTESTED` appears only after the main driver is selected. Enabling it changes the compiled driver's device-detection behavior by including support for untested Realtek 8723/8188/8191/8192 USB devices. The Kconfig text asks users to report results, signaling that this path has weaker hardware validation.

## Dependencies

`MAC80211` is required because the driver is written against the in-kernel mac80211 stack rather than a vendor-private wireless stack. `USB` is required because the supported chips are USB wireless devices. `LEDS_CLASS` is required because the driver exposes LED behavior through the LED class device API.

`RTL8XXXU_UNTESTED` depends on `RTL8XXXU`, so it cannot be enabled independently and cannot accidentally pull in the driver without the main option.

## Integration Points

The main integration point is kbuild. `CONFIG_RTL8XXXU` is consumed by the directory `Makefile` through `obj-$(CONFIG_RTL8XXXU) += rtl8xxxu.o`. The resulting module name documented in Kconfig must match the object target in Makefile.

The Kconfig help also sets user expectations for integration with adjacent Realtek drivers. It states that `rtl8xxxu` can coexist with `rtlwifi`, but users must control which module loads for overlapping hardware.

The feature description is an integration contract with distributions and users: the driver is smaller and mac80211-based, but has a limited feature set and does not support 40 MHz channels or power management according to this source.

## Risks

The `LEDS_CLASS` hard dependency means configurations without LED class support cannot build this driver, even if users do not care about LEDs.

The help text contains user-facing support claims. If the object list or USB ID handling changes without updating this text, kernel configuration help may advertise stale hardware coverage.

`RTL8XXXU_UNTESTED` broadens probe matching to less-validated hardware. That can improve coverage but risks binding `rtl8xxxu` to devices that would behave better with another Realtek driver or are not fully supported by the available chip-specific file operations.

The help text warns that the driver lacks 40 MHz channels and power management. Integrators should treat those as explicit limitations when deciding whether this config option is appropriate for a product kernel.

## Test/Build Signals

A configuration test should confirm that `RTL8XXXU` is visible only when `MAC80211`, `USB`, and `LEDS_CLASS` are available. A module build should produce `rtl8xxxu.ko` when the option is set to `m`.

Dependency validation should check that disabling any required subsystem hides or blocks the driver option. Enabling `RTL8XXXU_UNTESTED` should require the main driver and should not create a separate object or module.

Runtime signals are indirect: the correct module name should load, tested devices should bind without the untested option, and untested device matching should only appear when the secondary option is enabled.
