# Research: sources/linux/drivers/hid/amd-sfh-hid/Kconfig

## Purpose
This Kconfig file defines the AMD Sensor Fusion Hub HID driver option. It exposes support for AMD MP2/SFH sensors as HID sensor devices on AMD Ryzen-era platforms.

## Important APIs/Data Structures
- `menu "AMD SFH HID Support"` groups the option under the HID menu.
- The menu depends on `X86_64 || COMPILE_TEST` and `PCI`.
- `config AMD_SFH_HID` is a tristate named "AMD Sensor Fusion Hub".
- The option depends on `X86` and builds a module named `amd-sfh` when selected as `m`.

## Control Flow
There is no runtime control flow. Configuration visibility is determined first by the menu dependencies, then by the `AMD_SFH_HID` dependencies. The resulting symbol is consumed by the top-level HID Makefile and the local Makefile.

## Dependencies
The driver requires PCI and x86 platform support, with `COMPILE_TEST` permitting broader compile coverage at the menu level. The runtime driver later depends on PCI device matching for AMD MP2 IDs.

## Integration Points
`CONFIG_AMD_SFH_HID` controls `obj-$(CONFIG_AMD_SFH_HID) += amd-sfh-hid/` in the parent HID Makefile and `obj-$(CONFIG_AMD_SFH_HID) += amd_sfh.o` in the local Makefile.

## Risks
The menu-level `X86_64 || COMPILE_TEST` and symbol-level `X86` constraints must stay intentional. If dependencies become too narrow, compile-test coverage is lost; if too broad, architecture-specific code can fail to build.

## Test/Build Signals
Useful build signals are `CONFIG_AMD_SFH_HID=y` and `=m` on x86, plus `COMPILE_TEST` coverage where possible. A module build should produce `amd-sfh` from the local aggregate object.
