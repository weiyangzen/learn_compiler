# Research: sources/linux/net/nfc/Kconfig

## Purpose
`Kconfig` defines top-level NFC subsystem configuration, the NFC Digital protocol stack option, and inclusion points for NCI, HCI, NFC drivers, and lower NFC configuration menus.

## Important APIs/data structures
- `menuconfig NFC` enables the core NFC subsystem as built-in or module and depends on compatible RFKILL configuration.
- `config NFC_DIGITAL` enables the NFC Digital protocol stack and selects `CRC_CCITT` and `CRC_ITU_T`.
- `source` statements include `net/nfc/nci/Kconfig`, `net/nfc/hci/Kconfig`, and `drivers/nfc/Kconfig`.

## Control flow
Kconfig evaluation exposes `NFC` first. When enabled, the digital stack can be selected, and subordinate NCI, HCI, and driver menus are included.

## Dependencies
The file depends on Kconfig symbols for RFKILL and CRC libraries. It coordinates with the NFC Makefile, which maps `CONFIG_NFC` to `nfc.o` and `CONFIG_NFC_DIGITAL` to `nfc_digital.o`.

## Integration points
Driver Kconfigs depend on these core symbols. HCI configuration is included through `net/nfc/hci/Kconfig`; NCI and concrete NFC drivers are pulled in through their sourced Kconfig files.

## Risks
Wrong dependencies can expose drivers without the core subsystem or omit required CRC helpers for the digital stack. Module naming in help text must match Makefile targets for user expectations.

## Test/build signals
Build signals include `CONFIG_NFC=y/m` building the NFC core, `CONFIG_NFC_DIGITAL=y/m` building the digital stack and selecting CRC helpers, and menu visibility for NCI, HCI, and drivers only when dependencies are met.
