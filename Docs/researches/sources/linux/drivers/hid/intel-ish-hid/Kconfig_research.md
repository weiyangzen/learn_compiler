# Research: sources/linux/drivers/hid/intel-ish-hid/Kconfig

## Purpose
This Kconfig file defines user-visible configuration switches for Intel Integrated Sensor Hub HID support and optional host firmware loading.

## Important APIs/Data Structures
- `menu "Intel ISH HID support"` scopes the ISH options under an x86/PCI-capable menu.
- `config INTEL_ISH_HID` enables the core Intel ISH PCI IPC, ISHTP bus, and HID glue modules.
- `config INTEL_ISH_FIRMWARE_DOWNLOADER` enables the optional host firmware loader client and depends on `INTEL_ISH_HID`.

## Control Flow
Kernel configuration first exposes the menu only for `(X86_64 || COMPILE_TEST) && PCI`. Selecting `INTEL_ISH_HID` builds the base ISH stack on x86. Selecting `INTEL_ISH_FIRMWARE_DOWNLOADER` additionally builds firmware loading support, but only when the base stack is enabled.

## Dependencies
- Architecture and bus dependencies: X86/X86_64, COMPILE_TEST, and PCI.
- Build rules in the sibling `Makefile` consume the two config symbols.

## Integration Points
- `INTEL_ISH_HID` controls `intel-ishtp.o`, `intel-ish-ipc.o`, and `intel-ishtp-hid.o`.
- `INTEL_ISH_FIRMWARE_DOWNLOADER` controls `intel-ishtp-loader.o`.
- Help text documents the low-power sensor offload purpose for configurators.

## Risks
- The menu is x86/PCI-specific; non-x86 compile-test coverage is limited by the dependency expression.
- Firmware downloader depends on the base stack and x86, so missing base selection silently hides the loader.
- Help text names older processor generations and may not reflect all PCI IDs currently in the driver.

## Test/Build Signals
- `tristate` settings permit built-in or module builds.
- `default n` means ISH support is opt-in.
- Build coverage follows whether `CONFIG_INTEL_ISH_HID` and `CONFIG_INTEL_ISH_FIRMWARE_DOWNLOADER` are selected.
