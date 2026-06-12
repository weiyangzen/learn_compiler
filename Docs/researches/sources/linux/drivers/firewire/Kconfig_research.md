# Research: sources/linux/drivers/firewire/Kconfig

## Purpose
This Kconfig file defines the FireWire/IEEE 1394 driver stack configuration menu. It enables the core stack, OHCI controller driver, SBP-2 storage protocol, IP-over-1394 networking, Nosy analyzer support, and several KUnit test options.

## Important APIs/Data Structures
The key symbols are `FIREWIRE`, `FIREWIRE_OHCI`, `FIREWIRE_SBP2`, `FIREWIRE_NET`, `FIREWIRE_NOSY`, and KUnit symbols `FIREWIRE_KUNIT_UAPI_TEST`, `FIREWIRE_KUNIT_DEVICE_ATTRIBUTE_TEST`, `FIREWIRE_KUNIT_PACKET_SERDES_TEST`, `FIREWIRE_KUNIT_SELF_ID_SEQUENCE_HELPER_TEST`, and `FIREWIRE_KUNIT_OHCI_SERDES_TEST`. `FIREWIRE` selects `CRC_ITU_T`; other options add dependencies on `PCI`, `SCSI`, `INET`, `KUNIT`, or the core symbol.

## Control Flow
Configuration is arranged in a single menu guarded by `PCI || COMPILE_TEST`. Selecting `FIREWIRE` builds the core stack as built-in or module. Driver and test options then become available according to their dependencies. `KUNIT_ALL_TESTS` can default KUnit options on in test builds.

## Dependencies
The menu depends on kernel Kconfig infrastructure and coordinates with `drivers/firewire/Makefile`. Hardware drivers require PCI where relevant. Protocol drivers require their subsystem dependencies, such as SCSI for SBP-2 and INET for FireWire networking.

## Integration Points
These symbols drive Makefile object inclusion and feature visibility. `CONFIG_FIREWIRE_KUNIT_DEVICE_ATTRIBUTE_TEST` also controls whether `core-device.c` includes `device-attribute-test.c` directly. Module names documented here correspond to `firewire-core`, `firewire-ohci`, `firewire-sbp2`, `firewire-net`, and `nosy`.

## Risks
The core is described as not useful without a PCI controller even though `COMPILE_TEST` can expose it without PCI. KUnit tests are not production features and may pull internals into compilation. If a new object is added to the Makefile without a matching Kconfig symbol or dependency, build coverage can diverge.

## Test/Build Signals
Useful signals are `allyesconfig`/`allmodconfig` coverage, `COMPILE_TEST` builds, and KUnit boot output for enabled test symbols. Module builds should produce the documented module names and should fail early if dependencies such as SCSI, INET, PCI, or KUNIT are missing.
