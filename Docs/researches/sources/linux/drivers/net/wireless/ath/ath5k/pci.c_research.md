# Research: sources/linux/drivers/net/wireless/ath/ath5k/pci.c

## Purpose

`pci.c` is the ath5k PCI bus glue. It declares supported PCI IDs, implements PCI-backed EEPROM and MAC-address reads, maps device memory, allocates the mac80211 hardware object, initializes/deinitializes the ath5k hardware instance, and handles minimal suspend/resume LED and PCI retry-timeout restoration.

## Important APIs/Data Structures

- `ath5k_pci_id_table[]` lists supported Atheros and compatible PCI device IDs and is exported through `MODULE_DEVICE_TABLE()`.
- `ath5k_pci_read_cachesize()` provides bus cache-line size to common ath code.
- `ath5k_pci_eeprom_read()` implements `ath_bus_ops.eeprom_read` using AR5210 legacy or newer EEPROM command/status registers.
- `ath5k_hw_read_srev()` reads `AR5K_SREV` into `ah->ah_mac_srev`.
- `ath5k_pci_eeprom_read_mac()` reads EEPROM words `0x1d..0x1f` and validates the MAC is not all zero or all ones.
- `ath_pci_bus_ops` connects PCI-specific cache, EEPROM, and MAC-read functions to common attach.
- `ath5k_pci_probe()` and `ath5k_pci_remove()` are the PCI driver lifecycle callbacks.
- `ath5k_pci_driver` binds probe/remove and optional PM ops to the PCI core.

## Control Flow

Probe disables PCIe L0s, enables the PCI function, enforces a 32-bit DMA mask, fixes a zero cache-line-size register, sets latency timer and bus mastering, disables PCI retry timeout at config offset `0x41`, reserves BAR0, maps it with `pci_iomap()`, allocates `struct ieee80211_hw` with `ath5k_hw_ops`, fills ath5k private fields, and calls `ath5k_init_ah()` with PCI bus ops. On each failure, it unwinds only the resources acquired so far.

EEPROM reads start the hardware-specific read sequence, then poll `AR5K_EEPROM_STATUS` until `RDDONE`, fail on `RDERR`, and return the low 16 bits of `AR5K_EEPROM_DATA`. MAC reading uses the EEPROM read macro, assembles bytes from three words, and rejects invalid totals.

Remove reverses attach: `ath5k_deinit_ah()`, unmap BAR0, release region, disable device, free mac80211 hardware. Suspend turns off LEDs. Resume rewrites retry timeout and reenables configured LEDs.

## Dependencies

- Includes Linux PCI, nl80211, ethernet, and module headers plus ath5k/common headers.
- Depends on mac80211 allocation through `ieee80211_alloc_hw()` and the `ath5k_hw_ops` table from `mac80211-ops.c`.
- Uses register helpers and EEPROM macros from ath5k headers.
- Calls common ath5k lifecycle functions `ath5k_init_ah()` and `ath5k_deinit_ah()`.

## Integration Points

- This file is the PCI module entry point through `module_pci_driver()`.
- The bus ops supplied here are consumed by attach, EEPROM parsing, and hardware revision detection.
- `ath5k_hw_ops` connects the allocated hardware object to mac80211 callbacks.
- LED suspend/resume hooks call into `led.c`.
- AHB support has a separate bus file; this file owns only the PCI path.

## Risks

- Only 32-bit DMA is supported; systems requiring wider-only DMA masks will fail probe.
- EEPROM read timing depends on polling with `usleep_range(15, 20)` and `AR5K_TUNE_REGISTER_TIMEOUT`; broken hardware can delay attach or fail reads.
- PCI config writes to latency timer and retry timeout are hardware-policy decisions with platform side effects.
- Probe resource unwinding must stay aligned with acquisition order to avoid leaked BAR mappings or disabled devices.
- MAC validation only catches all-zero/all-ones aggregate cases, not multicast or locally invalid addresses.

## Test/Build Signals

- Build coverage should validate PCI ID macros and optional PM compilation.
- Probe logs include registration under a wiphy name and explicit errors for enable, DMA mask, region, mapping, allocation, and init failures.
- Runtime tests should cover attach/remove, suspend/resume, EEPROM reads, MAC address readout, and failure injection at each probe stage.
- Hardware coverage should include AR5210 and newer chips because EEPROM access paths differ.
