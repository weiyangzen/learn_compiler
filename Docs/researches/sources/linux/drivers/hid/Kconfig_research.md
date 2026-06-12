# Research: sources/linux/drivers/hid/Kconfig

## Purpose
This Kconfig file is the top-level configuration menu for Linux HID support. It enables the HID bus core, raw HID userspace access, UHID, the generic HID driver, haptic touchpad support, many special HID drivers, and it sources transport/subsystem menus including HID-BPF and AMD SFH HID.

## Important APIs/Data Structures
- `menuconfig HID_SUPPORT` gates the whole HID menu behind `INPUT`.
- `config HID` enables the core HID bus and generic HID layer.
- `config HIDRAW`, `config UHID`, and `config HID_GENERIC` expose common HID userspace and fallback paths.
- `config HID_KUNIT_TEST` selects HID unit-test coverage.
- `source "drivers/hid/bpf/Kconfig"` and `source "drivers/hid/amd-sfh-hid/Kconfig"` integrate the two subtrees in this work item.

## Control Flow
There is no runtime control flow. The build configuration flows from `HID_SUPPORT` to `HID`, then into the special driver menu and sourced child Kconfig files. The `usbhid` menu is sourced outside the `if HID` block so USB support can still be configured when the HID core is disabled.

## Dependencies
The main dependency is `INPUT`. Individual drivers add dependencies on buses, LEDs, I2C, USB, WMI, KUnit, or architecture features. The sourced AMD SFH and HID-BPF menus add their own PCI/X86 and BPF/ftrace requirements.

## Integration Points
This file is the configuration root consumed by `drivers/hid/Makefile`. It determines whether the core object, transport directories, vendor drivers, HID-BPF support, and AMD SFH support can be selected.

## Risks
Moving a sourced menu or changing the enclosing `if HID` blocks can silently hide whole driver families. Dependencies must stay aligned with Makefile object selections or invalid configurations can expose compile failures.

## Test/Build Signals
Useful signals include `olddefconfig`/`menuconfig` visibility checks, builds with `CONFIG_HID=y/m`, `CONFIG_HID_BPF=y`, `CONFIG_AMD_SFH_HID=m`, and KUnit builds for `CONFIG_HID_KUNIT_TEST`.
