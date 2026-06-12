# Research: sources/linux/drivers/platform/chrome/Kconfig

## Purpose
This file defines the ChromeOS/Chromebook platform support menu and all Kconfig symbols for ChromeOS ACPI helpers, laptop device instantiation, pstore, tablet mode, OF hardware probing, Chrome EC core/transports, EC child devices, Type-C helpers, USB-PD notifiers, and protocol KUnit tests.

## Important APIs/Data Structures
The top-level gate is `menuconfig CHROME_PLATFORMS`. Major symbols include `CHROMEOS_ACPI`, `CHROMEOS_LAPTOP`, `CHROMEOS_PSTORE`, `CHROMEOS_TBMC`, `CHROMEOS_OF_HW_PROBER`, `CROS_EC`, bus transports such as `CROS_EC_I2C`, `CROS_EC_ISHTP`, `CROS_EC_SPI`, `CROS_EC_UART`, and `CROS_EC_LPC`, plus child features such as `CROS_EC_CHARDEV`, `CROS_EC_LIGHTBAR`, `CROS_EC_DEBUGFS`, `CROS_EC_SYSFS`, `CROS_EC_TYPEC`, and `CROS_KUNIT_EC_PROTO_TEST`.

## Control Flow
Kconfig exposes the submenu only when `CHROME_PLATFORMS` dependencies are met. Enabling `CROS_EC` selects `CROS_EC_PROTO`; bus drivers depend on the core and their bus subsystems. Many EC child devices default to `MFD_CROS_EC_DEV`, meaning they follow the EC MFD device by default.

## Dependencies
Dependencies span ACPI, OF, I2C, X86/ARM/ARM64, INTEL_ISH_HID, HAS_IOPORT, DEBUG_FS, TYPEC, USB_ROLE_SWITCH, KUNIT, and other ChromeOS EC/MFD symbols.

## Integration Points
This Kconfig is sourced by `drivers/platform/Kconfig` and consumed by `drivers/platform/chrome/Makefile`. It controls whether the ChromeOS files in this work item are compiled and which subsystem APIs they can reference.

## Risks
The closing comment says `endif # CHROMEOS_PLATFORMS` while the symbol is `CHROME_PLATFORMS`; this is only a comment mismatch but can confuse maintainers. Dependency mistakes in this file can surface as compile failures in transports or child drivers, especially around optional ACPI/OF/debugfs/KUnit features.

## Test/Build Signals
Kconfig parsing plus `allmodconfig`, `allyesconfig`, and targeted configs for each Chrome EC transport validate symbol dependencies. `CROS_KUNIT_EC_PROTO_TEST` is an explicit in-tree test signal for protocol helpers, though the test source is outside this work item.
