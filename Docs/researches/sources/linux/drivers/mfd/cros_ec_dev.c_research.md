# Research: sources/linux/drivers/mfd/cros_ec_dev.c

## Purpose
Creates the ChromeOS EC user-visible class device and feature-driven MFD children. It classifies dedicated EC-like MCUs, probes EC features, registers appropriate hotplug subdevices, and provides cleanup for the EC dev platform node.

## Important APIs/Data Structures
- `cros_class` exposes devices under the `chromeos` class.
- `cros_mcu_devices[]` maps feature bits to dedicated MCU names for fingerprint, ISH, SCP, and touchpad controllers.
- `cros_subdevices[]` maps EC feature bits to MFD cell arrays such as CEC, GPIO, RTC, UCSI, WDT, LED, keyboard LED, and charge-control.
- Static MFD cell arrays cover platform chardev/debugfs/hwmon/sysfs, USB-PD charger/logger/notify, sensor hub, lightbar, PCHG, and VBC.
- `ec_device_probe()` performs allocation, class-device registration, feature checks, and child creation.

## Control Flow
Probe allocates `struct cros_ec_dev`, links it to the transport parent, initializes feature-cache flags, detects dedicated MCU type, creates the class device named from platform data, conditionally registers sensor hub and feature-backed children, handles USB-PD/UCSI interactions, adds legacy lightbar and OF PD-notify cases, probes PCHG count by EC command, registers always-present platform support children, and optionally adds VBC from DT. Remove unregisters MFD children and the class device.

## Dependencies
Depends on ChromeOS EC protocol/platform data helpers, MFD hotplug device registration, DMI, OF, platform bus, and the EC command interface supplied by the parent transport.

## Integration Points
This file sits above EC transport drivers and below many EC functional drivers. Userspace sees the class device while kernel children consume EC commands through shared `cros_ec_dev` state.

## Risks
Feature probing failures can suppress optional children. UCSI intentionally suppresses separate USB-PD charger registration. Some devices rely on legacy DMI/DT quirks rather than feature bits. Class-device lifetime uses a custom release that frees the allocated EC object.

## Test/Build Signals
Build with ChromeOS EC dev and selected EC child drivers. Runtime validation should cover standard EC and dedicated MCU naming, feature cache behavior, optional child creation, PCHG command probing, OF VBC/PD-notify cases, and remove cleanup.
