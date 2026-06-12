# Research: sources/linux/drivers/net/wireless/ath/ath5k/attach.c

## Purpose

This file performs low-level ath5k hardware attach and detach work. It identifies the MAC/PHY/radio revisions, wakes and sanity-checks the device, initializes EEPROM-backed state, applies PCIe SERDES settings, derives hardware capabilities, configures initial crypto and address state, initializes RF gain/noise-floor state, and tears down attach-time allocations.

## Important APIs/Data Structures

- `ath5k_hw_init()` is the public initialization entry point for hardware attach.
- `ath5k_hw_deinit()` marks the hardware invalid, frees RF banks, and detaches EEPROM state.
- `ath5k_hw_post()` is a local power-on self-test helper that writes/readbacks known patterns through selected registers.
- `struct ath5k_hw`, `struct ath_common`, `struct pci_dev`, and `struct ath5k_eeprom_info` carry the attach state, bus information, and EEPROM-derived settings.
- Silicon revision constants such as `AR5K_SREV_AR5212`, `AR5K_SREV_RAD_5413`, and `AR5K_RF2425` drive hardware identification.

## Control Flow

- `ath5k_hw_init()` seeds default runtime fields such as bandwidth, TX power, retry limits, antenna mode, ANI mode, noise floor, and current channel.
- It calls `ath5k_hw_read_srev()` and maps the MAC revision to `AR5K_AR5210`, `AR5K_AR5211`, or `AR5K_AR5212`, then initializes descriptor function pointers with `ath5k_hw_init_desc_functions()`.
- The device is woken with `ath5k_hw_nic_wakeup()`, then PHY and radio revisions are read and classified by radio switch logic and fallback MAC/PHY checks.
- Unsupported AR5416-era devices are rejected, then POST validates basic register read/write behavior.
- EEPROM initialization populates `ah_capabilities.cap_eeprom`; optional PCIe SERDES writes are applied for AR5212 PCIe devices; `ath5k_hw_set_capabilities()` derives mode/queue/counter/MRR features.
- Initial crypto capabilities, null MAC address, broadcast BSSID, opmode, RF gain, noise-floor history, and LED state are set before returning success.
- `ath5k_hw_deinit()` handles attach-layer cleanup after higher-level unregister and queue teardown have occurred.

## Dependencies

- Local hardware helpers from `ath5k.h` handle reset/wakeup, revision reads, EEPROM, capabilities, BSSID/opmode, RF gain, noise-floor history, and LEDs.
- `reg.h` provides the MMIO register names and bit fields used by POST and PCIe SERDES setup.
- `debug.h` provides `ATH5K_ERR()` diagnostics.
- Linux PCI helpers are used for `pci_is_pcie()`, and kernel allocation helpers are used for RF bank cleanup.

## Integration Points

- `base.c` calls `ath5k_hw_init()` from `ath5k_init_ah()` after bus operations and common state are initialized.
- `desc.c` must already support the selected `ah_version`, because attach assigns descriptor operation callbacks early.
- `caps.c` is invoked after EEPROM initialization, so capabilities depend on attach's radio and EEPROM classification.
- EEPROM and PHY modules provide radio revision, EEPROM detach, RF gain initialization, and noise-floor history setup.
- mac80211-visible crypto capability fields are set through `ath_common` before hardware registration completes.

## Risks

- Radio identification depends on revision heuristics and fallback cases; a misidentified PHY/radio combination could enable wrong bands, power tables, or init values.
- POST writes live registers and must restore the original values; failure paths before restoration would be dangerous, though the current loops restore after each register only on success.
- PCIe SERDES programming is a fixed magic-value sequence, so ordering and device selection are sensitive.
- Unsupported-chip filtering rejects part of the AR5416 range but allows AR2425/AR2417-era revisions through special cases; future silicon backports need careful checks.
- `ath5k_hw_deinit()` assumes interrupts are already down, so callers must preserve the higher-level teardown ordering.

## Test/Build Signals

- Build signal: `attach.c` must compile with PCI present and with the chosen ath5k bus configuration.
- Runtime signal: successful probe logs from `ath5k_init_ah()` should report expected MAC, PHY, and radio revisions after this file completes.
- Runtime signal: failures surface as `POST Failed`, `Couldn't identify radio revision`, `Device not yet supported`, EEPROM initialization errors, or capability errors.
- Hardware signal: RX/TX descriptor processing and channel availability after attach validate the selected `ah_version`, radio type, and capabilities.
