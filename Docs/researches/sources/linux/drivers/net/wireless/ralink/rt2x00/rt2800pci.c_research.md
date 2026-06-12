# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800pci.c

## Purpose
`rt2800pci.c` binds RT2800 MMIO/common logic to PCI and PCIe devices. It provides PCI-specific EEPROM access, firmware naming/upload, MCU sleep/wake sequencing, device state transitions, mac80211 operation tables, rt2x00 operation tables, and the PCI device ID table.

## Important APIs/Data Structures
Important functions include `rt2800pci_hwcrypt_disabled()`, `rt2800pci_mcu_status()`, EEPROM 93cx6 register read/write helpers, `rt2800pci_read_eeprom_pci()`, `rt2800pci_read_eeprom()`, `rt2800pci_get_firmware_name()`, `rt2800pci_write_firmware()`, `rt2800pci_enable_radio()`, `rt2800pci_set_state()`, and `rt2800pci_set_device_state()`. Static operation tables include `rt2800pci_mac80211_ops`, `rt2800pci_rt2800_ops`, `rt2800pci_rt2x00_ops`, and `rt2800pci_ops`.

## Control Flow
PCI probe calls `rt2x00pci_probe()` with `rt2800pci_ops`. Generic rt2x00 probe calls the RT2800/MMIO probe and queue setup through operation tables. EEPROM read first tries nvmem, then efuse, then 93cx6 serial EEPROM. Firmware name selection uses `rt3290.bin` for RT3290 and `rt2860.bin` otherwise. Firmware upload enables host RAM write, multiwrites the image to the firmware base, resets PBF state, and clears mailbox registers. Radio-on flows through MMIO enable, mailbox cleanup, MCU sleep token, and MCU wake token.

## Dependencies
This file depends on Linux PCI, 93cx6 EEPROM, mac80211 callbacks, `rt2x00pci`, `rt2x00mmio`, `rt2800lib`, `rt2800mmio`, and RT2800 register definitions. Hardware encryption can be disabled through the `nohwcrypt` module parameter.

## Integration Points
The PCI driver integrates with mac80211 through `ieee80211_ops`, with generic rt2x00 lifecycle through `rt2x00lib_ops`, with RT2800 common code through `rt2800_ops`, and with the kernel PCI core through `struct pci_driver`. The device ID table controls module autoloading and hardware matching.

## Risks
MCU command status polling has fixed retry timing and is skipped for SoC devices; incorrect chip-interface detection would break power sequencing. EEPROM source fallback order matters for platforms providing nvmem overrides. Firmware base, length, and mailbox writes are chip-sensitive. PCI ID table changes affect binding, including config-gated chip families.

## Test/Build Signals
Build with `CONFIG_RT2800PCI` and optional chip-family configs. Runtime signals include PCI probe binding, firmware request for `rt2860.bin` or `rt3290.bin`, EEPROM read success, `ieee80211_register_hw()` success, radio enable with MCU wake response, TX/RX interrupts from MMIO, and clean suspend/resume through PCI PM ops.
